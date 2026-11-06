# flowhunt.AmICitedEshopDiagnosticsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_eshop_data_health**](AmICitedEshopDiagnosticsApi.md#get_eshop_data_health) | **GET** /v2/amicited/eshop-diagnostics/data-health | Get Eshop Data Health
[**recheck_eshop_data_health**](AmICitedEshopDiagnosticsApi.md#recheck_eshop_data_health) | **POST** /v2/amicited/eshop-diagnostics/data-health/recheck | Recheck Eshop Data Health


# **get_eshop_data_health**
> AmICitedWebDataHealthResponse get_eshop_data_health(workspace_id, domain_id, start_date, end_date)

Get Eshop Data Health

Return latest daily checks through shared report authorization.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_web_data_health_response import AmICitedWebDataHealthResponse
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
    api_instance = flowhunt.AmICitedEshopDiagnosticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive

    try:
        # Get Eshop Data Health
        api_response = api_instance.get_eshop_data_health(workspace_id, domain_id, start_date, end_date)
        print("The response of AmICitedEshopDiagnosticsApi->get_eshop_data_health:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopDiagnosticsApi->get_eshop_data_health: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 

### Return type

[**AmICitedWebDataHealthResponse**](AmICitedWebDataHealthResponse.md)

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

# **recheck_eshop_data_health**
> AmICitedDataHealthRecheckResponse recheck_eshop_data_health(am_i_cited_data_health_recheck_request)

Recheck Eshop Data Health

Queue stale or missing daily checks through shared authorization.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_data_health_recheck_request import AmICitedDataHealthRecheckRequest
from flowhunt.models.am_i_cited_data_health_recheck_response import AmICitedDataHealthRecheckResponse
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
    api_instance = flowhunt.AmICitedEshopDiagnosticsApi(api_client)
    am_i_cited_data_health_recheck_request = flowhunt.AmICitedDataHealthRecheckRequest() # AmICitedDataHealthRecheckRequest | 

    try:
        # Recheck Eshop Data Health
        api_response = api_instance.recheck_eshop_data_health(am_i_cited_data_health_recheck_request)
        print("The response of AmICitedEshopDiagnosticsApi->recheck_eshop_data_health:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopDiagnosticsApi->recheck_eshop_data_health: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **am_i_cited_data_health_recheck_request** | [**AmICitedDataHealthRecheckRequest**](AmICitedDataHealthRecheckRequest.md)|  | 

### Return type

[**AmICitedDataHealthRecheckResponse**](AmICitedDataHealthRecheckResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

