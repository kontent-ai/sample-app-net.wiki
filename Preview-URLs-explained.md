The preview functionality in Kentico Cloud works in a way that you can define URL patterns for pages of various content types. These patterns may contain placeholders **{URLslug}** and **{Lang}**, which will be substituted with real values each time the "Preview" button is pressed.

![Set URL patterns for content types](https://i.imgur.com/s5E5PR9.png)

The "Preview" button (the eye glyph):

![The "Preview" button (the eye glyph)](https://i.imgur.com/eryO8mC.png)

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

## What exactly do these keys do? How do they work?

In order to really explain this, we have to start with the class that is inherited by all of the MVC controllers in the sample project: [ControllerBase](https://github.com/Kentico/cloud-sample-app-net/blob/master/DancingGoat/Controllers/ControllerBase.cs)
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

To break it down simply for the preview URL, we grab the preview API keys from the web.config, store them as a property in an options variable, and then pass the options into the DeliveryClient that we create.  This newly created client is used by the KC .Net SDK call located in an MVC controller:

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

Very early on in this DeliveryClient class, the endpoint URL is determined by the DeliveryOptions that we passed into it back in the ControllerBase in Sample #1:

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

