# flowhunt.AmICitedPlatformReportsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_platform_report_previews**](AmICitedPlatformReportsApi.md#get_platform_report_previews) | **GET** /v2/amicited/platform-report-previews | Get Platform Report Previews


# **get_platform_report_previews**
> AmICitedPlatformPreviewsResponse get_platform_report_previews(start_date, end_date, workspace_id, domain_id)

Get Platform Report Previews

Return card-specific aggregates from six concurrent warehouse jobs.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_previews_response import AmICitedPlatformPreviewsResponse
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
    api_instance = flowhunt.AmICitedPlatformReportsApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Platform Report Previews
        api_response = api_instance.get_platform_report_previews(start_date, end_date, workspace_id, domain_id)
        print("The response of AmICitedPlatformReportsApi->get_platform_report_previews:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformReportsApi->get_platform_report_previews: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AmICitedPlatformPreviewsResponse**](AmICitedPlatformPreviewsResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

