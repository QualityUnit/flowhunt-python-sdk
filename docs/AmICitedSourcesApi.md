# flowhunt.AmICitedSourcesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_amicited_sources**](AmICitedSourcesApi.md#list_amicited_sources) | **GET** /v2/amicited/sources | List Amicited Sources
[**list_top_cited_domains**](AmICitedSourcesApi.md#list_top_cited_domains) | **GET** /v2/amicited/sources/top-domains | List Top Cited Domains
[**search_cited_hosts**](AmICitedSourcesApi.md#search_cited_hosts) | **GET** /v2/amicited/sources/hosts | Search Cited Hosts


# **list_amicited_sources**
> AmICitedSourceListResponse list_amicited_sources(workspace_id, domain_id=domain_id, prompt_id=prompt_id, limit=limit, offset=offset, url_path=url_path, domain_name=domain_name)

List Amicited Sources

List the workspace's AmICited sources, optionally searching them.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_source_list_response import AmICitedSourceListResponse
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
    api_instance = flowhunt.AmICitedSourcesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Filter by AmICited domain (optional)
    prompt_id = 'prompt_id_example' # str | Filter by prompt (optional)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)
    url_path = 'url_path_example' # str | Search for citations whose URL path starts with this prefix, e.g. '/blog/'. Requires domain_id. A leading slash is optional. (optional)
    domain_name = 'domain_name_example' # str | Filter to citations of this host, e.g. 'example.com'. Requires domain_id. A full URL or a 'www.' host is normalized to the host. (optional)

    try:
        # List Amicited Sources
        api_response = api_instance.list_amicited_sources(workspace_id, domain_id=domain_id, prompt_id=prompt_id, limit=limit, offset=offset, url_path=url_path, domain_name=domain_name)
        print("The response of AmICitedSourcesApi->list_amicited_sources:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSourcesApi->list_amicited_sources: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Filter by AmICited domain | [optional] 
 **prompt_id** | **str**| Filter by prompt | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]
 **url_path** | **str**| Search for citations whose URL path starts with this prefix, e.g. &#39;/blog/&#39;. Requires domain_id. A leading slash is optional. | [optional] 
 **domain_name** | **str**| Filter to citations of this host, e.g. &#39;example.com&#39;. Requires domain_id. A full URL or a &#39;www.&#39; host is normalized to the host. | [optional] 

### Return type

[**AmICitedSourceListResponse**](AmICitedSourceListResponse.md)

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

# **list_top_cited_domains**
> AmICitedTopDomainsResponse list_top_cited_domains(workspace_id, domain_id=domain_id, limit=limit)

List Top Cited Domains

List the top cited domains across AmICited sources.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_top_domains_response import AmICitedTopDomainsResponse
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
    api_instance = flowhunt.AmICitedSourcesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Filter by AmICited domain (optional)
    limit = 20 # int |  (optional) (default to 20)

    try:
        # List Top Cited Domains
        api_response = api_instance.list_top_cited_domains(workspace_id, domain_id=domain_id, limit=limit)
        print("The response of AmICitedSourcesApi->list_top_cited_domains:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSourcesApi->list_top_cited_domains: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Filter by AmICited domain | [optional] 
 **limit** | **int**|  | [optional] [default to 20]

### Return type

[**AmICitedTopDomainsResponse**](AmICitedTopDomainsResponse.md)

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

# **search_cited_hosts**
> AmICitedCitedHostsResponse search_cited_hosts(workspace_id, domain_id, q, limit=limit)

Search Cited Hosts

Find hosts cited for a domain in the last 90 days, most cited first.

Searches a cached host list rather than the warehouse, so a search box can
call it on every pause in typing.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_cited_hosts_response import AmICitedCitedHostsResponse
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
    api_instance = flowhunt.AmICitedSourcesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain the hosts were cited for
    q = 'q_example' # str | Text a cited host must contain (case-insensitive).
    limit = 5 # int |  (optional) (default to 5)

    try:
        # Search Cited Hosts
        api_response = api_instance.search_cited_hosts(workspace_id, domain_id, q, limit=limit)
        print("The response of AmICitedSourcesApi->search_cited_hosts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSourcesApi->search_cited_hosts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain the hosts were cited for | 
 **q** | **str**| Text a cited host must contain (case-insensitive). | 
 **limit** | **int**|  | [optional] [default to 5]

### Return type

[**AmICitedCitedHostsResponse**](AmICitedCitedHostsResponse.md)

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

