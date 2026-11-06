# flowhunt.AmICitedWorkspaceOverviewApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_amicited_workspace_overview**](AmICitedWorkspaceOverviewApi.md#get_amicited_workspace_overview) | **GET** /v2/amicited/workspace-overview | Get Amicited Workspace Overview


# **get_amicited_workspace_overview**
> AmICitedWorkspaceOverviewResponse get_amicited_workspace_overview(workspace_id, period=period)

Get Amicited Workspace Overview

Return batched operational and analytics state for all workspace domains.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_workspace_overview_response import AmICitedWorkspaceOverviewResponse
from flowhunt.models.workspace_overview_period import WorkspaceOverviewPeriod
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
    api_instance = flowhunt.AmICitedWorkspaceOverviewApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    period = flowhunt.WorkspaceOverviewPeriod() # WorkspaceOverviewPeriod |  (optional)

    try:
        # Get Amicited Workspace Overview
        api_response = api_instance.get_amicited_workspace_overview(workspace_id, period=period)
        print("The response of AmICitedWorkspaceOverviewApi->get_amicited_workspace_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedWorkspaceOverviewApi->get_amicited_workspace_overview: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **period** | [**WorkspaceOverviewPeriod**](.md)|  | [optional] 

### Return type

[**AmICitedWorkspaceOverviewResponse**](AmICitedWorkspaceOverviewResponse.md)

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

