# flowhunt.AmICitedCMSApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_cms_content**](AmICitedCMSApi.md#create_cms_content) | **POST** /v2/amicited/cms/domains/{domain_id}/content | Create Cms Content
[**get_cms_connection**](AmICitedCMSApi.md#get_cms_connection) | **GET** /v2/amicited/cms/domains/{domain_id}/connection | Get Cms Connection
[**get_cms_content**](AmICitedCMSApi.md#get_cms_content) | **POST** /v2/amicited/cms/domains/{domain_id}/content/get | Get Cms Content
[**list_cms_content**](AmICitedCMSApi.md#list_cms_content) | **POST** /v2/amicited/cms/domains/{domain_id}/content/search | List Cms Content
[**list_cms_post_types**](AmICitedCMSApi.md#list_cms_post_types) | **GET** /v2/amicited/cms/domains/{domain_id}/post-types | List Cms Post Types
[**list_cms_taxonomy_terms**](AmICitedCMSApi.md#list_cms_taxonomy_terms) | **POST** /v2/amicited/cms/domains/{domain_id}/taxonomy-terms | List Cms Taxonomy Terms
[**publish_cms_content**](AmICitedCMSApi.md#publish_cms_content) | **POST** /v2/amicited/cms/domains/{domain_id}/content/{external_id}/publish | Publish Cms Content
[**set_cms_source**](AmICitedCMSApi.md#set_cms_source) | **PUT** /v2/amicited/cms/domains/{domain_id}/source | Set Cms Source


# **create_cms_content**
> CmsWriteResponse create_cms_content(domain_id, workspace_id, cms_content_create_request)

Create Cms Content

Create a page or post in the domain's CMS, as a draft by default.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_content_create_request import CmsContentCreateRequest
from flowhunt.models.cms_write_response import CmsWriteResponse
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    cms_content_create_request = flowhunt.CmsContentCreateRequest() # CmsContentCreateRequest | 

    try:
        # Create Cms Content
        api_response = api_instance.create_cms_content(domain_id, workspace_id, cms_content_create_request)
        print("The response of AmICitedCMSApi->create_cms_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->create_cms_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **cms_content_create_request** | [**CmsContentCreateRequest**](CmsContentCreateRequest.md)|  | 

### Return type

[**CmsWriteResponse**](CmsWriteResponse.md)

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

# **get_cms_connection**
> CmsConnectionResponse get_cms_connection(domain_id, workspace_id)

Get Cms Connection

Return which CMS the domain is connected to.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_connection_response import CmsConnectionResponse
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Cms Connection
        api_response = api_instance.get_cms_connection(domain_id, workspace_id)
        print("The response of AmICitedCMSApi->get_cms_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->get_cms_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CmsConnectionResponse**](CmsConnectionResponse.md)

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

# **get_cms_content**
> CmsContentResponse get_cms_content(domain_id, workspace_id, cms_content_get_request)

Get Cms Content

Return one item with its raw markup.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_content_get_request import CmsContentGetRequest
from flowhunt.models.cms_content_response import CmsContentResponse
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    cms_content_get_request = flowhunt.CmsContentGetRequest() # CmsContentGetRequest | 

    try:
        # Get Cms Content
        api_response = api_instance.get_cms_content(domain_id, workspace_id, cms_content_get_request)
        print("The response of AmICitedCMSApi->get_cms_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->get_cms_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **cms_content_get_request** | [**CmsContentGetRequest**](CmsContentGetRequest.md)|  | 

### Return type

[**CmsContentResponse**](CmsContentResponse.md)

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

# **list_cms_content**
> CmsContentPageResponse list_cms_content(domain_id, workspace_id, cms_content_list_request)

List Cms Content

Return one page of content ids of a type.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_content_list_request import CmsContentListRequest
from flowhunt.models.cms_content_page_response import CmsContentPageResponse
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    cms_content_list_request = flowhunt.CmsContentListRequest() # CmsContentListRequest | 

    try:
        # List Cms Content
        api_response = api_instance.list_cms_content(domain_id, workspace_id, cms_content_list_request)
        print("The response of AmICitedCMSApi->list_cms_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->list_cms_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **cms_content_list_request** | [**CmsContentListRequest**](CmsContentListRequest.md)|  | 

### Return type

[**CmsContentPageResponse**](CmsContentPageResponse.md)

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

# **list_cms_post_types**
> List[CmsPostTypeResponse] list_cms_post_types(domain_id, workspace_id)

List Cms Post Types

Return the content types the CMS stores.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_post_type_response import CmsPostTypeResponse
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Cms Post Types
        api_response = api_instance.list_cms_post_types(domain_id, workspace_id)
        print("The response of AmICitedCMSApi->list_cms_post_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->list_cms_post_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**List[CmsPostTypeResponse]**](CmsPostTypeResponse.md)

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

# **list_cms_taxonomy_terms**
> List[CmsTaxonomyTermResponse] list_cms_taxonomy_terms(domain_id, workspace_id, cms_taxonomy_terms_request)

List Cms Taxonomy Terms

Return the terms of one taxonomy.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_taxonomy_term_response import CmsTaxonomyTermResponse
from flowhunt.models.cms_taxonomy_terms_request import CmsTaxonomyTermsRequest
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    cms_taxonomy_terms_request = flowhunt.CmsTaxonomyTermsRequest() # CmsTaxonomyTermsRequest | 

    try:
        # List Cms Taxonomy Terms
        api_response = api_instance.list_cms_taxonomy_terms(domain_id, workspace_id, cms_taxonomy_terms_request)
        print("The response of AmICitedCMSApi->list_cms_taxonomy_terms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->list_cms_taxonomy_terms: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **cms_taxonomy_terms_request** | [**CmsTaxonomyTermsRequest**](CmsTaxonomyTermsRequest.md)|  | 

### Return type

[**List[CmsTaxonomyTermResponse]**](CmsTaxonomyTermResponse.md)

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

# **publish_cms_content**
> CmsWriteResponse publish_cms_content(domain_id, external_id, post_type, workspace_id)

Publish Cms Content

Publish a draft that exists in the domain's CMS.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_write_response import CmsWriteResponse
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    external_id = 'external_id_example' # str | 
    post_type = 'post_type_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Publish Cms Content
        api_response = api_instance.publish_cms_content(domain_id, external_id, post_type, workspace_id)
        print("The response of AmICitedCMSApi->publish_cms_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->publish_cms_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **external_id** | **str**|  | 
 **post_type** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CmsWriteResponse**](CmsWriteResponse.md)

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

# **set_cms_source**
> CmsConnectionResponse set_cms_source(domain_id, workspace_id, cms_source_update_request)

Set Cms Source

Choose, change or clear the domain's one CMS.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cms_connection_response import CmsConnectionResponse
from flowhunt.models.cms_source_update_request import CmsSourceUpdateRequest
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
    api_instance = flowhunt.AmICitedCMSApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    cms_source_update_request = flowhunt.CmsSourceUpdateRequest() # CmsSourceUpdateRequest | 

    try:
        # Set Cms Source
        api_response = api_instance.set_cms_source(domain_id, workspace_id, cms_source_update_request)
        print("The response of AmICitedCMSApi->set_cms_source:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCMSApi->set_cms_source: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **cms_source_update_request** | [**CmsSourceUpdateRequest**](CmsSourceUpdateRequest.md)|  | 

### Return type

[**CmsConnectionResponse**](CmsConnectionResponse.md)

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

