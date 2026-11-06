# flowhunt.AmICitedInboxApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_unread_count**](AmICitedInboxApi.md#get_unread_count) | **GET** /v2/amicited/inbox/unread-count | Get Unread Count
[**get_workspace_unread_count**](AmICitedInboxApi.md#get_workspace_unread_count) | **GET** /v2/amicited/inbox/workspace/unread-count | Get Workspace Unread Count
[**list_inbox_entries**](AmICitedInboxApi.md#list_inbox_entries) | **GET** /v2/amicited/inbox | List Inbox Entries
[**list_workspace_inbox_entries**](AmICitedInboxApi.md#list_workspace_inbox_entries) | **GET** /v2/amicited/inbox/workspace | List Workspace Inbox Entries
[**mark_amicited_inbox_all_read**](AmICitedInboxApi.md#mark_amicited_inbox_all_read) | **POST** /v2/amicited/inbox/read-all | Mark Amicited Inbox All Read
[**mark_amicited_inbox_entry_read**](AmICitedInboxApi.md#mark_amicited_inbox_entry_read) | **POST** /v2/amicited/inbox/{entry_id}/read | Mark Amicited Inbox Entry Read
[**mark_kinds_read**](AmICitedInboxApi.md#mark_kinds_read) | **POST** /v2/amicited/inbox/read-kinds | Mark Kinds Read
[**mark_workspace_all_read**](AmICitedInboxApi.md#mark_workspace_all_read) | **POST** /v2/amicited/inbox/workspace/read-all | Mark Workspace All Read


# **get_unread_count**
> AmICitedInboxUnreadCountResponse get_unread_count(workspace_id, domain_id)

Get Unread Count

Return the unread notification count for one AmICited domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_inbox_unread_count_response import AmICitedInboxUnreadCountResponse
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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Unread Count
        api_response = api_instance.get_unread_count(workspace_id, domain_id)
        print("The response of AmICitedInboxApi->get_unread_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->get_unread_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AmICitedInboxUnreadCountResponse**](AmICitedInboxUnreadCountResponse.md)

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

# **get_workspace_unread_count**
> AmICitedInboxUnreadCountResponse get_workspace_unread_count(workspace_id)

Get Workspace Unread Count

Return the unread notification count for an AmICited workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_inbox_unread_count_response import AmICitedInboxUnreadCountResponse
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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Workspace Unread Count
        api_response = api_instance.get_workspace_unread_count(workspace_id)
        print("The response of AmICitedInboxApi->get_workspace_unread_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->get_workspace_unread_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedInboxUnreadCountResponse**](AmICitedInboxUnreadCountResponse.md)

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

# **list_inbox_entries**
> AmICitedInboxListResponse list_inbox_entries(workspace_id, domain_id, status=status, page=page, page_size=page_size)

List Inbox Entries

Return a filterable, paginated persistent notification feed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_inbox_list_response import AmICitedInboxListResponse
from flowhunt.models.inbox_status import InboxStatus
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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    status = flowhunt.InboxStatus() # InboxStatus | Notification status (optional)
    page = 1 # int | One-indexed page (optional) (default to 1)
    page_size = 50 # int | Entries per page (optional) (default to 50)

    try:
        # List Inbox Entries
        api_response = api_instance.list_inbox_entries(workspace_id, domain_id, status=status, page=page, page_size=page_size)
        print("The response of AmICitedInboxApi->list_inbox_entries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->list_inbox_entries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **status** | [**InboxStatus**](.md)| Notification status | [optional] 
 **page** | **int**| One-indexed page | [optional] [default to 1]
 **page_size** | **int**| Entries per page | [optional] [default to 50]

### Return type

[**AmICitedInboxListResponse**](AmICitedInboxListResponse.md)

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

# **list_workspace_inbox_entries**
> AmICitedInboxListResponse list_workspace_inbox_entries(workspace_id, status=status, kind_prefix=kind_prefix, page=page, page_size=page_size)

List Workspace Inbox Entries

Return a filterable, paginated workspace notification feed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_inbox_list_response import AmICitedInboxListResponse
from flowhunt.models.inbox_status import InboxStatus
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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status = flowhunt.InboxStatus() # InboxStatus | Notification status (optional)
    kind_prefix = 'kind_prefix_example' # str | Comma-separated notification kind prefixes (optional)
    page = 1 # int | One-indexed page (optional) (default to 1)
    page_size = 50 # int | Entries per page (optional) (default to 50)

    try:
        # List Workspace Inbox Entries
        api_response = api_instance.list_workspace_inbox_entries(workspace_id, status=status, kind_prefix=kind_prefix, page=page, page_size=page_size)
        print("The response of AmICitedInboxApi->list_workspace_inbox_entries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->list_workspace_inbox_entries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **status** | [**InboxStatus**](.md)| Notification status | [optional] 
 **kind_prefix** | **str**| Comma-separated notification kind prefixes | [optional] 
 **page** | **int**| One-indexed page | [optional] [default to 1]
 **page_size** | **int**| Entries per page | [optional] [default to 50]

### Return type

[**AmICitedInboxListResponse**](AmICitedInboxListResponse.md)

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

# **mark_amicited_inbox_all_read**
> Completed mark_amicited_inbox_all_read(workspace_id, domain_id)

Mark Amicited Inbox All Read

Mark every unread notification in the domain as read.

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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Mark Amicited Inbox All Read
        api_response = api_instance.mark_amicited_inbox_all_read(workspace_id, domain_id)
        print("The response of AmICitedInboxApi->mark_amicited_inbox_all_read:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->mark_amicited_inbox_all_read: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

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

# **mark_amicited_inbox_entry_read**
> AmICitedInboxEntryResponse mark_amicited_inbox_entry_read(entry_id, workspace_id, domain_id)

Mark Amicited Inbox Entry Read

Mark a persistent notification as read.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_inbox_entry_response import AmICitedInboxEntryResponse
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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    entry_id = 'entry_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Mark Amicited Inbox Entry Read
        api_response = api_instance.mark_amicited_inbox_entry_read(entry_id, workspace_id, domain_id)
        print("The response of AmICitedInboxApi->mark_amicited_inbox_entry_read:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->mark_amicited_inbox_entry_read: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entry_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AmICitedInboxEntryResponse**](AmICitedInboxEntryResponse.md)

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

# **mark_kinds_read**
> Completed mark_kinds_read(workspace_id, domain_id, kind)

Mark Kinds Read

Mark the domain's unread notifications of these kinds as read.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.inbox_kind import InboxKind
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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    kind = [flowhunt.InboxKind()] # List[InboxKind] | Notification kinds to mark read

    try:
        # Mark Kinds Read
        api_response = api_instance.mark_kinds_read(workspace_id, domain_id, kind)
        print("The response of AmICitedInboxApi->mark_kinds_read:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->mark_kinds_read: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **kind** | [**List[InboxKind]**](InboxKind.md)| Notification kinds to mark read | 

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

# **mark_workspace_all_read**
> Completed mark_workspace_all_read(workspace_id)

Mark Workspace All Read

Mark every unread notification in the workspace as read.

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
    api_instance = flowhunt.AmICitedInboxApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Mark Workspace All Read
        api_response = api_instance.mark_workspace_all_read(workspace_id)
        print("The response of AmICitedInboxApi->mark_workspace_all_read:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedInboxApi->mark_workspace_all_read: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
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

