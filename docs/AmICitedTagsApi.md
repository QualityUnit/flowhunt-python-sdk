# flowhunt.AmICitedTagsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_amicited_tag**](AmICitedTagsApi.md#create_amicited_tag) | **POST** /v2/amicited/tags | Create Amicited Tag
[**delete_amicited_tag**](AmICitedTagsApi.md#delete_amicited_tag) | **DELETE** /v2/amicited/tags/{tag_id} | Delete Amicited Tag
[**list_amicited_tags**](AmICitedTagsApi.md#list_amicited_tags) | **GET** /v2/amicited/tags | List Amicited Tags
[**update_amicited_tag**](AmICitedTagsApi.md#update_amicited_tag) | **PUT** /v2/amicited/tags/{tag_id} | Update Amicited Tag


# **create_amicited_tag**
> AmICitedTagResponse create_amicited_tag(workspace_id, am_i_cited_tag_create_request)

Create Amicited Tag

Create a new AmICited tag.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_tag_create_request import AmICitedTagCreateRequest
from flowhunt.models.am_i_cited_tag_response import AmICitedTagResponse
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
    api_instance = flowhunt.AmICitedTagsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_tag_create_request = flowhunt.AmICitedTagCreateRequest() # AmICitedTagCreateRequest | 

    try:
        # Create Amicited Tag
        api_response = api_instance.create_amicited_tag(workspace_id, am_i_cited_tag_create_request)
        print("The response of AmICitedTagsApi->create_amicited_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedTagsApi->create_amicited_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_tag_create_request** | [**AmICitedTagCreateRequest**](AmICitedTagCreateRequest.md)|  | 

### Return type

[**AmICitedTagResponse**](AmICitedTagResponse.md)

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

# **delete_amicited_tag**
> Completed delete_amicited_tag(tag_id, workspace_id)

Delete Amicited Tag

Delete an AmICited tag.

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
    api_instance = flowhunt.AmICitedTagsApi(api_client)
    tag_id = 'tag_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Amicited Tag
        api_response = api_instance.delete_amicited_tag(tag_id, workspace_id)
        print("The response of AmICitedTagsApi->delete_amicited_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedTagsApi->delete_amicited_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tag_id** | **str**|  | 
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

# **list_amicited_tags**
> List[AmICitedTagResponse] list_amicited_tags(workspace_id, domain_hash)

List Amicited Tags

List all AmICited tags for the given workspace + domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_tag_response import AmICitedTagResponse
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
    api_instance = flowhunt.AmICitedTagsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_hash = 'domain_hash_example' # str | AmICitedDomain hash to filter tags by.

    try:
        # List Amicited Tags
        api_response = api_instance.list_amicited_tags(workspace_id, domain_hash)
        print("The response of AmICitedTagsApi->list_amicited_tags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedTagsApi->list_amicited_tags: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_hash** | **str**| AmICitedDomain hash to filter tags by. | 

### Return type

[**List[AmICitedTagResponse]**](AmICitedTagResponse.md)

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

# **update_amicited_tag**
> AmICitedTagResponse update_amicited_tag(tag_id, workspace_id, am_i_cited_tag_update_request)

Update Amicited Tag

Update an AmICited tag.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_tag_response import AmICitedTagResponse
from flowhunt.models.am_i_cited_tag_update_request import AmICitedTagUpdateRequest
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
    api_instance = flowhunt.AmICitedTagsApi(api_client)
    tag_id = 'tag_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_tag_update_request = flowhunt.AmICitedTagUpdateRequest() # AmICitedTagUpdateRequest | 

    try:
        # Update Amicited Tag
        api_response = api_instance.update_amicited_tag(tag_id, workspace_id, am_i_cited_tag_update_request)
        print("The response of AmICitedTagsApi->update_amicited_tag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedTagsApi->update_amicited_tag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tag_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **am_i_cited_tag_update_request** | [**AmICitedTagUpdateRequest**](AmICitedTagUpdateRequest.md)|  | 

### Return type

[**AmICitedTagResponse**](AmICitedTagResponse.md)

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

