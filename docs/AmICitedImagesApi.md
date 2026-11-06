# flowhunt.AmICitedImagesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**generate_amicited_images**](AmICitedImagesApi.md#generate_amicited_images) | **POST** /v2/amicited/images/generate | Generate Amicited Images


# **generate_amicited_images**
> AmICitedImageGenerateResponse generate_amicited_images(workspace_id, am_i_cited_image_generate_request)

Generate Amicited Images

Generate images with Photomatic AI; spends PhotoAI credits.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_image_generate_request import AmICitedImageGenerateRequest
from flowhunt.models.am_i_cited_image_generate_response import AmICitedImageGenerateResponse
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKeyHeader
configuration.api_key['APIKeyHeader'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKeyHeader'] = 'Bearer'

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedImagesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_image_generate_request = flowhunt.AmICitedImageGenerateRequest() # AmICitedImageGenerateRequest | 

    try:
        # Generate Amicited Images
        api_response = api_instance.generate_amicited_images(workspace_id, am_i_cited_image_generate_request)
        print("The response of AmICitedImagesApi->generate_amicited_images:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImagesApi->generate_amicited_images: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_image_generate_request** | [**AmICitedImageGenerateRequest**](AmICitedImageGenerateRequest.md)|  | 

### Return type

[**AmICitedImageGenerateResponse**](AmICitedImageGenerateResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

