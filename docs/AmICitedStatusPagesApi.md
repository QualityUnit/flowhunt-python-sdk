# flowhunt.AmICitedStatusPagesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_status_page**](AmICitedStatusPagesApi.md#create_status_page) | **POST** /v2/amicited/uptime/status-pages | Create Status Page
[**delete_status_page**](AmICitedStatusPagesApi.md#delete_status_page) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id} | Delete Status Page
[**delete_status_page_subscriber**](AmICitedStatusPagesApi.md#delete_status_page_subscriber) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers/{subscriber_id} | Delete Status Page Subscriber
[**get_status_page**](AmICitedStatusPagesApi.md#get_status_page) | **GET** /v2/amicited/uptime/status-pages/{status_page_id} | Get Status Page
[**list_status_page_subscribers**](AmICitedStatusPagesApi.md#list_status_page_subscribers) | **GET** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers | List Status Page Subscribers
[**list_status_pages**](AmICitedStatusPagesApi.md#list_status_pages) | **GET** /v2/amicited/uptime/status-pages | List Status Pages
[**update_status_page**](AmICitedStatusPagesApi.md#update_status_page) | **PATCH** /v2/amicited/uptime/status-pages/{status_page_id} | Update Status Page


# **create_status_page**
> StatusPageSchema create_status_page(workspace_id, status_page_create_request)

Create Status Page

Create a status page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.status_page_create_request import StatusPageCreateRequest
from flowhunt.models.status_page_schema import StatusPageSchema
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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status_page_create_request = flowhunt.StatusPageCreateRequest() # StatusPageCreateRequest | 

    try:
        # Create Status Page
        api_response = api_instance.create_status_page(workspace_id, status_page_create_request)
        print("The response of AmICitedStatusPagesApi->create_status_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->create_status_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **status_page_create_request** | [**StatusPageCreateRequest**](StatusPageCreateRequest.md)|  | 

### Return type

[**StatusPageSchema**](StatusPageSchema.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_status_page**
> Completed delete_status_page(status_page_id, workspace_id)

Delete Status Page

Delete a status page.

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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    status_page_id = 'status_page_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Status Page
        api_response = api_instance.delete_status_page(status_page_id, workspace_id)
        print("The response of AmICitedStatusPagesApi->delete_status_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->delete_status_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status_page_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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

# **delete_status_page_subscriber**
> Completed delete_status_page_subscriber(status_page_id, subscriber_id, workspace_id)

Delete Status Page Subscriber

Delete a subscriber from a status page.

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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    status_page_id = 'status_page_id_example' # str | 
    subscriber_id = 'subscriber_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Status Page Subscriber
        api_response = api_instance.delete_status_page_subscriber(status_page_id, subscriber_id, workspace_id)
        print("The response of AmICitedStatusPagesApi->delete_status_page_subscriber:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->delete_status_page_subscriber: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status_page_id** | **str**|  | 
 **subscriber_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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

# **get_status_page**
> StatusPageSchema get_status_page(status_page_id, workspace_id)

Get Status Page

Return a status page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.status_page_schema import StatusPageSchema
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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    status_page_id = 'status_page_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Status Page
        api_response = api_instance.get_status_page(status_page_id, workspace_id)
        print("The response of AmICitedStatusPagesApi->get_status_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->get_status_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status_page_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**StatusPageSchema**](StatusPageSchema.md)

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

# **list_status_page_subscribers**
> StatusPageSubscriberListResponse list_status_page_subscribers(status_page_id, workspace_id)

List Status Page Subscribers

Return subscribers for a status page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.status_page_subscriber_list_response import StatusPageSubscriberListResponse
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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    status_page_id = 'status_page_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Status Page Subscribers
        api_response = api_instance.list_status_page_subscribers(status_page_id, workspace_id)
        print("The response of AmICitedStatusPagesApi->list_status_page_subscribers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->list_status_page_subscribers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status_page_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**StatusPageSubscriberListResponse**](StatusPageSubscriberListResponse.md)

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

# **list_status_pages**
> StatusPageListResponse list_status_pages(workspace_id)

List Status Pages

Return status pages configured in the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.status_page_list_response import StatusPageListResponse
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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Status Pages
        api_response = api_instance.list_status_pages(workspace_id)
        print("The response of AmICitedStatusPagesApi->list_status_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->list_status_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**StatusPageListResponse**](StatusPageListResponse.md)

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

# **update_status_page**
> StatusPageSchema update_status_page(status_page_id, workspace_id, status_page_update_request)

Update Status Page

Update a status page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.status_page_schema import StatusPageSchema
from flowhunt.models.status_page_update_request import StatusPageUpdateRequest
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
    api_instance = flowhunt.AmICitedStatusPagesApi(api_client)
    status_page_id = 'status_page_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status_page_update_request = flowhunt.StatusPageUpdateRequest() # StatusPageUpdateRequest | 

    try:
        # Update Status Page
        api_response = api_instance.update_status_page(status_page_id, workspace_id, status_page_update_request)
        print("The response of AmICitedStatusPagesApi->update_status_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedStatusPagesApi->update_status_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status_page_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **status_page_update_request** | [**StatusPageUpdateRequest**](StatusPageUpdateRequest.md)|  | 

### Return type

[**StatusPageSchema**](StatusPageSchema.md)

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

