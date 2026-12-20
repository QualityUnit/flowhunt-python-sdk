# flowhunt.AmICitedKeywordListsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_keywords_to_list**](AmICitedKeywordListsApi.md#add_keywords_to_list) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords | Add Keywords To List
[**create_keyword_list**](AmICitedKeywordListsApi.md#create_keyword_list) | **POST** /v2/amicited/keyword-lists | Create Keyword List
[**delete_keyword_list**](AmICitedKeywordListsApi.md#delete_keyword_list) | **DELETE** /v2/amicited/keyword-lists/{list_id} | Delete Keyword List
[**get_keyword_list**](AmICitedKeywordListsApi.md#get_keyword_list) | **GET** /v2/amicited/keyword-lists/{list_id} | Get Keyword List
[**list_keyword_lists**](AmICitedKeywordListsApi.md#list_keyword_lists) | **GET** /v2/amicited/keyword-lists | List Keyword Lists
[**remove_keywords_from_list**](AmICitedKeywordListsApi.md#remove_keywords_from_list) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords/remove | Remove Keywords From List
[**update_keyword_list**](AmICitedKeywordListsApi.md#update_keyword_list) | **PATCH** /v2/amicited/keyword-lists/{list_id} | Update Keyword List


# **add_keywords_to_list**
> KeywordListDetailResponse add_keywords_to_list(list_id, keyword_list_add_request)

Add Keywords To List

Add researched keywords to a list, up to 1000 in total.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_list_add_request import KeywordListAddRequest
from flowhunt.models.keyword_list_detail_response import KeywordListDetailResponse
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    list_id = 'list_id_example' # str | 
    keyword_list_add_request = flowhunt.KeywordListAddRequest() # KeywordListAddRequest | 

    try:
        # Add Keywords To List
        api_response = api_instance.add_keywords_to_list(list_id, keyword_list_add_request)
        print("The response of AmICitedKeywordListsApi->add_keywords_to_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->add_keywords_to_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_id** | **str**|  | 
 **keyword_list_add_request** | [**KeywordListAddRequest**](KeywordListAddRequest.md)|  | 

### Return type

[**KeywordListDetailResponse**](KeywordListDetailResponse.md)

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

# **create_keyword_list**
> KeywordListDetailResponse create_keyword_list(keyword_list_create_request)

Create Keyword List

Save a new list, private unless shared, with optional keywords.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_list_create_request import KeywordListCreateRequest
from flowhunt.models.keyword_list_detail_response import KeywordListDetailResponse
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    keyword_list_create_request = flowhunt.KeywordListCreateRequest() # KeywordListCreateRequest | 

    try:
        # Create Keyword List
        api_response = api_instance.create_keyword_list(keyword_list_create_request)
        print("The response of AmICitedKeywordListsApi->create_keyword_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->create_keyword_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword_list_create_request** | [**KeywordListCreateRequest**](KeywordListCreateRequest.md)|  | 

### Return type

[**KeywordListDetailResponse**](KeywordListDetailResponse.md)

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

# **delete_keyword_list**
> delete_keyword_list(list_id, workspace_id, domain_id)

Delete Keyword List

Delete a list with its keywords.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    list_id = 'list_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Delete Keyword List
        api_instance.delete_keyword_list(list_id, workspace_id, domain_id)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->delete_keyword_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_keyword_list**
> KeywordListDetailResponse get_keyword_list(list_id, workspace_id, domain_id)

Get Keyword List

Return one list with its keywords.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_list_detail_response import KeywordListDetailResponse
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    list_id = 'list_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Keyword List
        api_response = api_instance.get_keyword_list(list_id, workspace_id, domain_id)
        print("The response of AmICitedKeywordListsApi->get_keyword_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->get_keyword_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**KeywordListDetailResponse**](KeywordListDetailResponse.md)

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

# **list_keyword_lists**
> KeywordListsResponse list_keyword_lists(workspace_id, domain_id)

List Keyword Lists

Return the shared lists and the caller's own on the domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_lists_response import KeywordListsResponse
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # List Keyword Lists
        api_response = api_instance.list_keyword_lists(workspace_id, domain_id)
        print("The response of AmICitedKeywordListsApi->list_keyword_lists:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->list_keyword_lists: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**KeywordListsResponse**](KeywordListsResponse.md)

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

# **remove_keywords_from_list**
> KeywordListDetailResponse remove_keywords_from_list(list_id, keyword_list_remove_request)

Remove Keywords From List

Remove keywords from a list.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_list_detail_response import KeywordListDetailResponse
from flowhunt.models.keyword_list_remove_request import KeywordListRemoveRequest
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    list_id = 'list_id_example' # str | 
    keyword_list_remove_request = flowhunt.KeywordListRemoveRequest() # KeywordListRemoveRequest | 

    try:
        # Remove Keywords From List
        api_response = api_instance.remove_keywords_from_list(list_id, keyword_list_remove_request)
        print("The response of AmICitedKeywordListsApi->remove_keywords_from_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->remove_keywords_from_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_id** | **str**|  | 
 **keyword_list_remove_request** | [**KeywordListRemoveRequest**](KeywordListRemoveRequest.md)|  | 

### Return type

[**KeywordListDetailResponse**](KeywordListDetailResponse.md)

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

# **update_keyword_list**
> KeywordListSummaryResponse update_keyword_list(list_id, keyword_list_update_request)

Update Keyword List

Rename, star or (creator only) share a list; a star shows for everyone.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_list_summary_response import KeywordListSummaryResponse
from flowhunt.models.keyword_list_update_request import KeywordListUpdateRequest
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
    api_instance = flowhunt.AmICitedKeywordListsApi(api_client)
    list_id = 'list_id_example' # str | 
    keyword_list_update_request = flowhunt.KeywordListUpdateRequest() # KeywordListUpdateRequest | 

    try:
        # Update Keyword List
        api_response = api_instance.update_keyword_list(list_id, keyword_list_update_request)
        print("The response of AmICitedKeywordListsApi->update_keyword_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordListsApi->update_keyword_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_id** | **str**|  | 
 **keyword_list_update_request** | [**KeywordListUpdateRequest**](KeywordListUpdateRequest.md)|  | 

### Return type

[**KeywordListSummaryResponse**](KeywordListSummaryResponse.md)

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

