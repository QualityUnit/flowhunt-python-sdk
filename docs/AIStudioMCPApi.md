# flowhunt.AIStudioMCPApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_aistudio_mcp_connection**](AIStudioMCPApi.md#get_aistudio_mcp_connection) | **GET** /v2/aistudio/mcp | Get Aistudio Mcp Connection
[**list_aistudio_mcp_connections**](AIStudioMCPApi.md#list_aistudio_mcp_connections) | **GET** /v2/aistudio/mcp/connections | List Aistudio Mcp Connections
[**revoke_aistudio_mcp_connection**](AIStudioMCPApi.md#revoke_aistudio_mcp_connection) | **DELETE** /v2/aistudio/mcp/connections/{connection_id} | Revoke Aistudio Mcp Connection


# **get_aistudio_mcp_connection**
> AIStudioMCPConnectionResponse get_aistudio_mcp_connection(workspace_id)

Get Aistudio Mcp Connection

Return the always-on MCP endpoint URL and this workspace's eligibility.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.ai_studio_mcp_connection_response import AIStudioMCPConnectionResponse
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
    api_instance = flowhunt.AIStudioMCPApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Aistudio Mcp Connection
        api_response = api_instance.get_aistudio_mcp_connection(workspace_id)
        print("The response of AIStudioMCPApi->get_aistudio_mcp_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIStudioMCPApi->get_aistudio_mcp_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AIStudioMCPConnectionResponse**](AIStudioMCPConnectionResponse.md)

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

# **list_aistudio_mcp_connections**
> AIStudioMCPConnectionsResponse list_aistudio_mcp_connections(workspace_id)

List Aistudio Mcp Connections

Return the clients holding a live OAuth grant on this workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.ai_studio_mcp_connections_response import AIStudioMCPConnectionsResponse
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
    api_instance = flowhunt.AIStudioMCPApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Aistudio Mcp Connections
        api_response = api_instance.list_aistudio_mcp_connections(workspace_id)
        print("The response of AIStudioMCPApi->list_aistudio_mcp_connections:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIStudioMCPApi->list_aistudio_mcp_connections: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AIStudioMCPConnectionsResponse**](AIStudioMCPConnectionsResponse.md)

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

# **revoke_aistudio_mcp_connection**
> Completed revoke_aistudio_mcp_connection(connection_id, workspace_id)

Revoke Aistudio Mcp Connection

Disconnect one client from this workspace's MCP endpoint.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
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
    api_instance = flowhunt.AIStudioMCPApi(api_client)
    connection_id = 'connection_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Revoke Aistudio Mcp Connection
        api_response = api_instance.revoke_aistudio_mcp_connection(connection_id, workspace_id)
        print("The response of AIStudioMCPApi->revoke_aistudio_mcp_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIStudioMCPApi->revoke_aistudio_mcp_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**Completed**](Completed.md)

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

