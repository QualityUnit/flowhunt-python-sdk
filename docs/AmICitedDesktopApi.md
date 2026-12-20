# flowhunt.AmICitedDesktopApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**report_desktop_usage**](AmICitedDesktopApi.md#report_desktop_usage) | **POST** /v2/amicited/desktop/usage | Report Desktop Usage


# **report_desktop_usage**
> DesktopUsageEventResponse report_desktop_usage(desktop_usage_event_request)

Report Desktop Usage

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.desktop_usage_event_request import DesktopUsageEventRequest
from flowhunt.models.desktop_usage_event_response import DesktopUsageEventResponse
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
    api_instance = flowhunt.AmICitedDesktopApi(api_client)
    desktop_usage_event_request = flowhunt.DesktopUsageEventRequest() # DesktopUsageEventRequest | 

    try:
        # Report Desktop Usage
        api_response = api_instance.report_desktop_usage(desktop_usage_event_request)
        print("The response of AmICitedDesktopApi->report_desktop_usage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDesktopApi->report_desktop_usage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **desktop_usage_event_request** | [**DesktopUsageEventRequest**](DesktopUsageEventRequest.md)|  | 

### Return type

[**DesktopUsageEventResponse**](DesktopUsageEventResponse.md)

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

