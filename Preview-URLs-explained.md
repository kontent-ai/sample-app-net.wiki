The preview functionality in Kentico Cloud (referred to as KC later) works in a way that you can define URL patterns for pages of various content types. These patterns may contain the placeholders **{URLslug}** and **{Lang}**, which will be substituted with real values each time the "Preview" button is pressed.

![Set URL patterns for content types](https://i.imgur.com/s5E5PR9.png)

The "Preview" button (the eyeball glyph):

![The "Preview" button (the eyeball glyph)](https://i.imgur.com/eryO8mC.png)

**Important:** The URL patterns above should **correspond to relative URLs of MVC controllers** of the Dancing Goat sample app. This is because our sample MVC app is designed in the traditional way - one controller per content type.

To make it work, set the `UsePreviewApi` environment value to `true` and paste the preview key to the `PreviewApiKey` environment value.

![Getting the preview key](https://i.imgur.com/47pa3sf.png)

The environment values in your local web.config file should look like the following:

```
<appSettings>
    ...
    <add key="ProjectId" value="YOUR_PROJECT_ID" />
    <add key="UsePreviewApi" value="true"/>
    <add key="PreviewApiKey" value="YOUR_DELIVERY_PREVIEW_API_KEY" />
    ...
</appSettings>
```

The detailed steps can be seen in [the last section below](#setting-up-the-preview-url-in-kentico-cloud).

## What exactly do these keys do? How do they work?

In order to really explain this, we have to start with the class that is inherited by all of the MVC controllers in the sample project: [ControllerBase](https://github.com/Kentico/cloud-sample-app-net/blob/master/DancingGoat/Controllers/ControllerBase.cs).
ControllerBase is the controller responsible for creating the DeliveryClients that the MVC controllers use to interact with the Kentico Cloud API. ControllerBase contains a method called CreateDeliveryClient that (among other things) returns KC DeliveryOptions using the GetDeliveryOptions method. This method leverages the .Net ConfigurationProvider to get key/value pairs from the web.config file.

**Sample #1**

```csharp
public static DeliveryClient CreateDeliveryClient()
{
    // Use the provider to get environment variables.
    var provider = new ConfigurationManagerProvider();

    // Build DeliveryOptions with default or explicit values.
    var options = provider.GetDeliveryOptions();
    options.ProjectId = options.ProjectId ?? AppSettingProvider.DefaultProjectId.ToString();
    var clientInstance = new DeliveryClient(options);
    clientInstance.CodeFirstModelProvider.TypeProvider = new CustomTypeProvider();
    clientInstance.ContentLinkUrlResolver = new CustomContentLinkUrlResolver();
    return clientInstance;
}
```

For the preview URL, we grab the preview API keys from the web.config, store them as a property in an options variable, and then pass the options into the DeliveryClient that we create.  This newly created client is used by the KC .Net SDK call located in an MVC controller:

**Sample #2**

```csharp
public class ArticlesController : ControllerBase
{
    public async Task<ActionResult> Index()
    {
        var response = await client.GetItemsAsync<Article>(
            new EqualsFilter("system.type", "article"),
            new OrderParameter("elements.post_date", SortOrder.Descending),
            new ElementsParameter("teaser_image", "post_date", "summary", "url_pattern", "title")
        );
    
        return View(response.Items);
    }
}
```

You can see the client from the **Sample #1** being used in the controller in the **Sample #2**. Since we know the preview API keys were present in the web.config when the ControllerBase created the DeliveryClient, we can be confident that this GetItemsAsync method will use the preview API and return unpublished content if it is available.

### Want to be 100% sure? Let's dig deeper

You can check out the [DeliveryClient source code](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/DeliveryClient.cs).

Very early on in this DeliveryClient class, the endpoint URL is determined by the DeliveryOptions that we passed into it back in the ControllerBase in **Sample #1**:

**Sample #3** ([link](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/DeliveryClient.cs#L64))

```csharp
private DeliveryEndpointUrlBuilder UrlBuilder
{
    get { return _urlBuilder ?? (_urlBuilder = new DeliveryEndpointUrlBuilder(_deliveryOptions)); }
}
```

This method passes the options as a parameter to the DeliveryEndpointUrlBuilder which determines (among other things) whether to use the ProductionEndpoint (https://deliver.kenticocloud.com/{0}) or PreviewEndpoint (https://preview-deliver.kenticocloud.com/{0}):

**Sample #4** ([link](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/DeliveryEndpointUrlBuilder.cs#L95))

```csharp
private string GetUrl(string path, string[] parameters = null)
{
    var endpointUrl = string.Format(_deliveryOptions.UsePreviewApi ? _deliveryOptions.PreviewEndpoint : _deliveryOptions.ProductionEndpoint, Uri.EscapeDataString(_deliveryOptions.ProjectId));
}
```

The GetItemsAsync method takes in the parameters from the Controller, builds out the rest of the URL, then passes this endpoint URL to the GetDeliverResponseAsync method:

**Sample #5** ([link](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/DeliveryClient.cs#L276))

```csharp
public async Task<DeliveryItemListingResponse> GetItemsAsync(IEnumerable<IQueryParameter> parameters)
{
    var endpointUrl = UrlBuilder.GetItemsUrl(parameters);
    var response = await GetDeliverResponseAsync(endpointUrl);
 
    return new DeliveryItemListingResponse(response, this, endpointUrl);
}
```

The GetDeliverResponseAsync method checks to ensure that the PreviewApi key is present and adds the authentication header to the HttpRequestMessage necessary for retrieving the preview content:

**Sample #6** ([link](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/DeliveryClient.cs#L507))

```csharp
private async Task<JObject> GetDeliverResponseAsync(string endpointUrl)
{
   //…other conditions …
   // ~line 525
    if (_deliveryOptions.UsePreviewApi && !string.IsNullOrEmpty(_deliveryOptions.PreviewApiKey))
    {
        message.Headers.Authorization = new AuthenticationHeaderValue("Bearer", _deliveryOptions.PreviewApiKey);
    }
}
```

## How can I prevent these keys from being present in my live/production version of the application?

This is more of a generic development question rather than a Kentico-specific one, and there are multiple approaches, but providing an example of a way to achieve this may be helpful.

The cloud sample site is already setup to leverage [.NET web.config transformations](https://msdn.microsoft.com/en-us/library/dd465326(v=vs.110).aspx), so we can use this approach.  In the cloud sample solution, you’ll see _Web.Debug.config_ and _Web.Release.config_ files located under the main _Web.config_ file. These files effectively alter the contents of the Web.config file when the project is deployed/published depending upon the publish profile configuration (seen in **Step #3** below).  You can see in _Web.Release.config_, the file already contains the transformation:

```
<system.web>
    <compilation xdt:Transform="RemoveAttributes(debug)" />
</system.web>
```

This transformation is removing the attribute _debug="true"_ from `<compilation debug="true" targetFramework="4.6.1" />` in the _Web.config_ when the "Release" configuration is being used during the publish process.

### Step #2

We can tap into this functionality by adding our own web.config transformation to the Web.Release.config file.  We will remove the two preview API key elements completely when we publish using the “Release” configuration to prevent unpublished content from being retrieved by our "Release" deployment of the site:

```
<appSettings>
    <add key="UsePreviewApi" xdt:Transform="Remove" xdt:Locator="Match(key)"/>
    <add key="PreviewApiKey" xdt:Transform="Remove" xdt:Locator="Match(key)"/>
</appSettings>
```

### Step #3: Configure the Publish Profile and Publish the Project

In Visual Studio:
1. Select the project in the solution explorer
1. Click the "Build" menu at the top toolbar and select "Publish _[project name]_"
1. Select "Folder" and choose a folder within the project (I used the default value "bin\Release\PublishOutput"). At this point, you can see in the "Profile Summary" that there is a "Configuration" property set to "Release".  This means that the Web.Release.config transformation rules are going to be used during this publish.  This can be changed by clicking Settings, but for the purpose of this exercise, we won’t do this
1. Click "Publish".

You will now have a deployed version of the site in the _~\bin\Release\PublishOutput_ folder.

### Step #4: Configure IIS for both the Development and Live site URLs

Since it is a typical practice to have testing sites setup under "Default Web Site" (localhost) in a full version of IIS, it makes sense to have this sample site setup the same way for consistency.  Please remember that this is not the **only** way, nor is it a best practice recommendation; it is just **a** way to do set up the sample site in IIS.

**Prerequisite step:** Put the sample project directory into the inetpub/wwwroot directory and convert it into a web application in IIS.

**The Development site:**

Similar to all of the other web application/sites we test with, you can convert the sample project to an application in IIS by performing the following:

1. Open IIS
1. Expand "Sites"
1. Expand "Default Web Site"
1. Right click the sample site folder and select "Convert to Application"
1. Select the Application Pool to be used
1. Select the site and click "Advanced Settings"
1. Change the Physical path to target the DancingGoat directory: _C:\inetpub\wwwroot\cloud-sample-app-net-master\DancingGoat_

At this point, you should be able to use the “Browse *:80 link from within IIS to launch the sample site in the browser.  Since this isn’t targeting the “Release” version of the site, the preview API keys in the web.config will be used when browsing, so you should see unpublished content if it is available.

**The Live site:**

In order to simulate a Live environment that doesn’t use the preview API, we will want to create a new application in IIS:

1. Right-click the “Default Web Site” and select “Add Application”
1. Add the site name as an “Alias” (I used “cloud-sample-live” for this example)
1. Select the application pool you want the site to use
1. Select the newly created application and click "Advanced Settings"
1. Change the "Physical path" to target the published output.  By default the publish folder profile creates a directory containing the necessary .config and .dll files at: **~\<your site>\bin\Release\PublishOutput**.

Once the physical path has been pointed at the published version of the site, you should be able to visit the live site with the Live site URL.

## Setting up the Preview URL in Kentico Cloud

Now that the front-end application is setup to use the preview URL, and IIS is setup to support a "Live" and "Development" deployment of the application, we can setup the preview functionality in the Kentico Cloud interface.

The [Help article](https://help.kenticocloud.com/define-content-structure/preview/configuring-preview-of-content-items) is useful for setting up new preview URLs, but for the sake of example, we want to use an existing content item that has a pre-existing URL slug.

1. Navigate to the article “Coffee Beverages Explained” in the “Inventory”
1. Click “Create new version” at the top of the content item to create a new “Draft”
1. Add “PREVIEW” in the “Title” element. This will act as an indictor duroing our tests to show whether we are seeing the draft or published version of the content
    1. Leave this content item as a “Draft”
1. Navigate to “Preview URLs”
1. Check the box “Article” to enable the preview functionality for this content type
1. Add the “Development” URL we setup in IIS including the {Lang} and {URLslug} macros: 
1. http://localhost/cloud-sample-app-net-master/{Lang}/articles/{URLslug}
1. Open the unpublished “Coffee Beverages Explained” article in the "Inventory" and click the eyeball icon
    1. This should show the article with “PREVIEW” draft content in the article title
1. Copy the article's URL and paste it into a new browser tab
1. Change the URL to the “Live” URL we setup in IIS earlier. Example:

_http://localhost/cloud-sample-app-net-master/en-US/articles/coffee-beverages-explained_
to
_http://localhost/cloud-sample-live/en-US/articles/coffee-beverages-explained_

You’ll see in step 10 we have two functioning URLs: one showing preview content, and the other showing the published content.  You’re done!  Hopefully this helped clear up questions you may have had about how the preview URLs work and how to set them up. Feel free to contact us via the Intercom chat inside Kentico Cloud or on the https://kenticocloud.com/ website with any questions about or recommendations for the article.

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/cloud-sample-app-net/wiki/Preview-URLs-explained?pixel)