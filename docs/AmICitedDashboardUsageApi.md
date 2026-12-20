# flowhunt.AmICitedDashboardUsageApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**report_dashboard_usage**](AmICitedDashboardUsageApi.md#report_dashboard_usage) | **POST** /v2/amicited/dashboard/usage | Report Dashboard Usage


# **report_dashboard_usage**
> DashboardUsageResponse report_dashboard_usage(workspace_id, dashboard_usage_request)

Report Dashboard Usage

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.dashboard_usage_request import DashboardUsageRequest
from flowhunt.models.dashboard_usage_response import DashboardUsageResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedDashboardUsageApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    dashboard_usage_request = flowhunt.DashboardUsageRequest() # DashboardUsageRequest | 

    try:
        # Report Dashboard Usage
        api_response = api_instance.report_dashboard_usage(workspace_id, dashboard_usage_request)
        print("The response of AmICitedDashboardUsageApi->report_dashboard_usage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDashboardUsageApi->report_dashboard_usage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **dashboard_usage_request** | [**DashboardUsageRequest**](DashboardUsageRequest.md)|  | 

### Return type

[**DashboardUsageResponse**](DashboardUsageResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

