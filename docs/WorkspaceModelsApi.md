# flowhunt.WorkspaceModelsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_delete_workspace_models**](WorkspaceModelsApi.md#bulk_delete_workspace_models) | **POST** /v2/workspace_models/delete | Bulk Delete Workspace Models
[**create_workspace_model**](WorkspaceModelsApi.md#create_workspace_model) | **POST** /v2/workspace_models/create | Create Workspace Model
[**delete_workspace_model**](WorkspaceModelsApi.md#delete_workspace_model) | **DELETE** /v2/workspace_models/{workspace_model_id} | Delete Workspace Model
[**get_available_models**](WorkspaceModelsApi.md#get_available_models) | **GET** /v2/workspace_models/available | Get Available Models
[**search_workspace_models**](WorkspaceModelsApi.md#search_workspace_models) | **POST** /v2/workspace_models/search | Search Workspace Models
[**set_default_workspace_model**](WorkspaceModelsApi.md#set_default_workspace_model) | **POST** /v2/workspace_models/{workspace_model_id}/set-default | Set Default Workspace Model
[**update_workspace_model**](WorkspaceModelsApi.md#update_workspace_model) | **PUT** /v2/workspace_models/{workspace_model_id} | Update Workspace Model


# **bulk_delete_workspace_models**
> Completed bulk_delete_workspace_models(workspace_id, workspace_model_bulk_delete_request)

Bulk Delete Workspace Models

Delete several workspace models in one request.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.workspace_model_bulk_delete_request import WorkspaceModelBulkDeleteRequest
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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    workspace_model_bulk_delete_request = flowhunt.WorkspaceModelBulkDeleteRequest() # WorkspaceModelBulkDeleteRequest | 

    try:
        # Bulk Delete Workspace Models
        api_response = api_instance.bulk_delete_workspace_models(workspace_id, workspace_model_bulk_delete_request)
        print("The response of WorkspaceModelsApi->bulk_delete_workspace_models:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->bulk_delete_workspace_models: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **workspace_model_bulk_delete_request** | [**WorkspaceModelBulkDeleteRequest**](WorkspaceModelBulkDeleteRequest.md)|  | 

### Return type

[**Completed**](Completed.md)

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

# **create_workspace_model**
> WorkspaceModelResponse create_workspace_model(workspace_id, workspace_model_create_request)

Create Workspace Model

Create a workspace model.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.workspace_model_create_request import WorkspaceModelCreateRequest
from flowhunt.models.workspace_model_response import WorkspaceModelResponse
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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    workspace_model_create_request = flowhunt.WorkspaceModelCreateRequest() # WorkspaceModelCreateRequest | 

    try:
        # Create Workspace Model
        api_response = api_instance.create_workspace_model(workspace_id, workspace_model_create_request)
        print("The response of WorkspaceModelsApi->create_workspace_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->create_workspace_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **workspace_model_create_request** | [**WorkspaceModelCreateRequest**](WorkspaceModelCreateRequest.md)|  | 

### Return type

[**WorkspaceModelResponse**](WorkspaceModelResponse.md)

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

# **delete_workspace_model**
> Completed delete_workspace_model(workspace_model_id, workspace_id)

Delete Workspace Model

Delete a single workspace model.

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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_model_id = 'workspace_model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Workspace Model
        api_response = api_instance.delete_workspace_model(workspace_model_id, workspace_id)
        print("The response of WorkspaceModelsApi->delete_workspace_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->delete_workspace_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_model_id** | **str**|  | 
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

# **get_available_models**
> AvailableModelsResponse get_available_models(workspace_id)

Get Available Models

Model catalog for the AI Agent / Deep Agent dropdown (workspace models + built-ins).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.available_models_response import AvailableModelsResponse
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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Available Models
        api_response = api_instance.get_available_models(workspace_id)
        print("The response of WorkspaceModelsApi->get_available_models:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->get_available_models: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AvailableModelsResponse**](AvailableModelsResponse.md)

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

# **search_workspace_models**
> List[WorkspaceModelResponse] search_workspace_models(workspace_id, workspace_model_search_request)

Search Workspace Models

List the workspace's models, optionally filtered by name.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.workspace_model_response import WorkspaceModelResponse
from flowhunt.models.workspace_model_search_request import WorkspaceModelSearchRequest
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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    workspace_model_search_request = flowhunt.WorkspaceModelSearchRequest() # WorkspaceModelSearchRequest | 

    try:
        # Search Workspace Models
        api_response = api_instance.search_workspace_models(workspace_id, workspace_model_search_request)
        print("The response of WorkspaceModelsApi->search_workspace_models:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->search_workspace_models: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **workspace_model_search_request** | [**WorkspaceModelSearchRequest**](WorkspaceModelSearchRequest.md)|  | 

### Return type

[**List[WorkspaceModelResponse]**](WorkspaceModelResponse.md)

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

# **set_default_workspace_model**
> WorkspaceModelResponse set_default_workspace_model(workspace_model_id, workspace_id)

Set Default Workspace Model

Mark a workspace model as the workspace default for AI / Deep Agent.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.workspace_model_response import WorkspaceModelResponse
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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_model_id = 'workspace_model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Set Default Workspace Model
        api_response = api_instance.set_default_workspace_model(workspace_model_id, workspace_id)
        print("The response of WorkspaceModelsApi->set_default_workspace_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->set_default_workspace_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_model_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**WorkspaceModelResponse**](WorkspaceModelResponse.md)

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

# **update_workspace_model**
> WorkspaceModelResponse update_workspace_model(workspace_model_id, workspace_id, workspace_model_update_request)

Update Workspace Model

Update an existing workspace model.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.workspace_model_response import WorkspaceModelResponse
from flowhunt.models.workspace_model_update_request import WorkspaceModelUpdateRequest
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
    api_instance = flowhunt.WorkspaceModelsApi(api_client)
    workspace_model_id = 'workspace_model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    workspace_model_update_request = flowhunt.WorkspaceModelUpdateRequest() # WorkspaceModelUpdateRequest | 

    try:
        # Update Workspace Model
        api_response = api_instance.update_workspace_model(workspace_model_id, workspace_id, workspace_model_update_request)
        print("The response of WorkspaceModelsApi->update_workspace_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspaceModelsApi->update_workspace_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_model_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **workspace_model_update_request** | [**WorkspaceModelUpdateRequest**](WorkspaceModelUpdateRequest.md)|  | 

### Return type

[**WorkspaceModelResponse**](WorkspaceModelResponse.md)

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

