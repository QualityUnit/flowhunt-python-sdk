# flowhunt.AmICitedMCPApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_amicited_mcp_connection**](AmICitedMCPApi.md#get_amicited_mcp_connection) | **GET** /v2/amicited/mcp | Get Amicited Mcp Connection
[**list_amicited_mcp_connections**](AmICitedMCPApi.md#list_amicited_mcp_connections) | **GET** /v2/amicited/mcp/connections | List Amicited Mcp Connections
[**revoke_amicited_mcp_connection**](AmICitedMCPApi.md#revoke_amicited_mcp_connection) | **DELETE** /v2/amicited/mcp/connections/{connection_id} | Revoke Amicited Mcp Connection


# **get_amicited_mcp_connection**
> AmICitedMCPConnectionResponse get_amicited_mcp_connection(workspace_id)

Get Amicited Mcp Connection

Return the always-on MCP endpoint URL and this workspace's eligibility.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_mcp_connection_response import AmICitedMCPConnectionResponse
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
    api_instance = flowhunt.AmICitedMCPApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Amicited Mcp Connection
        api_response = api_instance.get_amicited_mcp_connection(workspace_id)
        print("The response of AmICitedMCPApi->get_amicited_mcp_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMCPApi->get_amicited_mcp_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedMCPConnectionResponse**](AmICitedMCPConnectionResponse.md)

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

# **list_amicited_mcp_connections**
> AmICitedMCPConnectionsResponse list_amicited_mcp_connections(workspace_id)

List Amicited Mcp Connections

Return the clients holding a live OAuth grant on this workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_mcp_connections_response import AmICitedMCPConnectionsResponse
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
    api_instance = flowhunt.AmICitedMCPApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Mcp Connections
        api_response = api_instance.list_amicited_mcp_connections(workspace_id)
        print("The response of AmICitedMCPApi->list_amicited_mcp_connections:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMCPApi->list_amicited_mcp_connections: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedMCPConnectionsResponse**](AmICitedMCPConnectionsResponse.md)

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

# **revoke_amicited_mcp_connection**
> Completed revoke_amicited_mcp_connection(connection_id, workspace_id)

Revoke Amicited Mcp Connection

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
    api_instance = flowhunt.AmICitedMCPApi(api_client)
    connection_id = 'connection_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Revoke Amicited Mcp Connection
        api_response = api_instance.revoke_amicited_mcp_connection(connection_id, workspace_id)
        print("The response of AmICitedMCPApi->revoke_amicited_mcp_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMCPApi->revoke_amicited_mcp_connection: %s\n" % e)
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

