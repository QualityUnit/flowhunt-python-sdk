# flowhunt.AmICitedBingWebmasterToolsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**generate_indexnow_key**](AmICitedBingWebmasterToolsApi.md#generate_indexnow_key) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/generate-key | Generate Indexnow Key
[**get_bing_wmt_crawl_issues**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_crawl_issues) | **GET** /v2/amicited/bing-webmaster-platform/crawl/issues | Get Bing Wmt Crawl Issues
[**get_bing_wmt_crawl_stats**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_crawl_stats) | **GET** /v2/amicited/bing-webmaster-platform/crawl/stats | Get Bing Wmt Crawl Stats
[**get_bing_wmt_directories**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_directories) | **GET** /v2/amicited/bing-webmaster-platform/directories | Get Bing Wmt Directories
[**get_bing_wmt_overview**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_overview) | **GET** /v2/amicited/bing-webmaster-platform/overview | Get Bing Wmt Overview
[**get_bing_wmt_pages**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_pages) | **GET** /v2/amicited/bing-webmaster-platform/pages | Get Bing Wmt Pages
[**get_bing_wmt_queries**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_queries) | **GET** /v2/amicited/bing-webmaster-platform/queries | Get Bing Wmt Queries
[**get_bing_wmt_url_submission_quota**](AmICitedBingWebmasterToolsApi.md#get_bing_wmt_url_submission_quota) | **GET** /v2/amicited/bing-webmaster-platform/url-submission/quota | Get Bing Wmt Url Submission Quota
[**get_indexnow_status**](AmICitedBingWebmasterToolsApi.md#get_indexnow_status) | **GET** /v2/amicited/bing-webmaster-platform/indexnow/ | Get Indexnow Status
[**set_indexnow_auto_submit**](AmICitedBingWebmasterToolsApi.md#set_indexnow_auto_submit) | **PATCH** /v2/amicited/bing-webmaster-platform/indexnow/auto-submit | Set Indexnow Auto Submit
[**set_indexnow_key**](AmICitedBingWebmasterToolsApi.md#set_indexnow_key) | **PUT** /v2/amicited/bing-webmaster-platform/indexnow/key | Set Indexnow Key
[**submit_bing_wmt_url**](AmICitedBingWebmasterToolsApi.md#submit_bing_wmt_url) | **POST** /v2/amicited/bing-webmaster-platform/url-submission | Submit Bing Wmt Url
[**submit_bing_wmt_url_batch**](AmICitedBingWebmasterToolsApi.md#submit_bing_wmt_url_batch) | **POST** /v2/amicited/bing-webmaster-platform/url-submission/batch | Submit Bing Wmt Url Batch
[**submit_indexnow_urls**](AmICitedBingWebmasterToolsApi.md#submit_indexnow_urls) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/submit | Submit Indexnow Urls
[**verify_indexnow_key_file**](AmICitedBingWebmasterToolsApi.md#verify_indexnow_key_file) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/verify-key-file | Verify Indexnow Key File


# **generate_indexnow_key**
> IndexNowStatusResponse generate_indexnow_key(index_now_scoped_request)

Generate Indexnow Key

Generate and store a random encrypted key.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.index_now_scoped_request import IndexNowScopedRequest
from flowhunt.models.index_now_status_response import IndexNowStatusResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    index_now_scoped_request = flowhunt.IndexNowScopedRequest() # IndexNowScopedRequest | 

    try:
        # Generate Indexnow Key
        api_response = api_instance.generate_indexnow_key(index_now_scoped_request)
        print("The response of AmICitedBingWebmasterToolsApi->generate_indexnow_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->generate_indexnow_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index_now_scoped_request** | [**IndexNowScopedRequest**](IndexNowScopedRequest.md)|  | 

### Return type

[**IndexNowStatusResponse**](IndexNowStatusResponse.md)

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

# **get_bing_wmt_crawl_issues**
> BingWMTCrawlIssuesResponse get_bing_wmt_crawl_issues(workspace_id, domain_id)

Get Bing Wmt Crawl Issues

Return live crawl issues for the mapped Bing site.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.bing_wmt_crawl_issues_response import BingWMTCrawlIssuesResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Bing Wmt Crawl Issues
        api_response = api_instance.get_bing_wmt_crawl_issues(workspace_id, domain_id)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_crawl_issues:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_crawl_issues: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**BingWMTCrawlIssuesResponse**](BingWMTCrawlIssuesResponse.md)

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

# **get_bing_wmt_crawl_stats**
> BingWMTCrawlStatsResponse get_bing_wmt_crawl_stats(workspace_id, domain_id)

Get Bing Wmt Crawl Stats

Return live crawl statistics for the mapped Bing site.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.bing_wmt_crawl_stats_response import BingWMTCrawlStatsResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Bing Wmt Crawl Stats
        api_response = api_instance.get_bing_wmt_crawl_stats(workspace_id, domain_id)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_crawl_stats:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_crawl_stats: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**BingWMTCrawlStatsResponse**](BingWMTCrawlStatsResponse.md)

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

# **get_bing_wmt_directories**
> BingWMTGroupedResponse get_bing_wmt_directories(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Bing Wmt Directories

Return the immediate child directories of `directory`, with their totals.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.bing_wmt_grouped_response import BingWMTGroupedResponse
from flowhunt.models.organic_search_group import OrganicSearchGroup
from flowhunt.models.organic_search_sort import OrganicSearchSort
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Bing Wmt Directories
        api_response = api_instance.get_bing_wmt_directories(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_directories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_directories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**BingWMTGroupedResponse**](BingWMTGroupedResponse.md)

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

# **get_bing_wmt_overview**
> BingWMTOverviewResponse get_bing_wmt_overview(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Bing Wmt Overview

Return Bing totals and trends for current and comparison periods.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.bing_wmt_overview_response import BingWMTOverviewResponse
from flowhunt.models.organic_search_group import OrganicSearchGroup
from flowhunt.models.organic_search_sort import OrganicSearchSort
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Bing Wmt Overview
        api_response = api_instance.get_bing_wmt_overview(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_overview: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**BingWMTOverviewResponse**](BingWMTOverviewResponse.md)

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

# **get_bing_wmt_pages**
> BingWMTGroupedResponse get_bing_wmt_pages(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Bing Wmt Pages

Return a filtered page-grain Bing report page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.bing_wmt_grouped_response import BingWMTGroupedResponse
from flowhunt.models.organic_search_group import OrganicSearchGroup
from flowhunt.models.organic_search_sort import OrganicSearchSort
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Bing Wmt Pages
        api_response = api_instance.get_bing_wmt_pages(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**BingWMTGroupedResponse**](BingWMTGroupedResponse.md)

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

# **get_bing_wmt_queries**
> BingWMTGroupedResponse get_bing_wmt_queries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Bing Wmt Queries

Return a filtered query-grain Bing report page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.bing_wmt_grouped_response import BingWMTGroupedResponse
from flowhunt.models.organic_search_group import OrganicSearchGroup
from flowhunt.models.organic_search_sort import OrganicSearchSort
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Bing Wmt Queries
        api_response = api_instance.get_bing_wmt_queries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, group=group, search=search, page=page, query=query, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_queries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_queries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**BingWMTGroupedResponse**](BingWMTGroupedResponse.md)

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

# **get_bing_wmt_url_submission_quota**
> BingWMTURLSubmissionQuotaResponse get_bing_wmt_url_submission_quota(workspace_id, domain_id)

Get Bing Wmt Url Submission Quota

Return live URL submission quota for the mapped Bing site.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.bing_wmturl_submission_quota_response import BingWMTURLSubmissionQuotaResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Bing Wmt Url Submission Quota
        api_response = api_instance.get_bing_wmt_url_submission_quota(workspace_id, domain_id)
        print("The response of AmICitedBingWebmasterToolsApi->get_bing_wmt_url_submission_quota:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_bing_wmt_url_submission_quota: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**BingWMTURLSubmissionQuotaResponse**](BingWMTURLSubmissionQuotaResponse.md)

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

# **get_indexnow_status**
> IndexNowStatusResponse get_indexnow_status(workspace_id, domain_id)

Get Indexnow Status

Return stored-key and verification-file setup state.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.index_now_status_response import IndexNowStatusResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Indexnow Status
        api_response = api_instance.get_indexnow_status(workspace_id, domain_id)
        print("The response of AmICitedBingWebmasterToolsApi->get_indexnow_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->get_indexnow_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**IndexNowStatusResponse**](IndexNowStatusResponse.md)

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

# **set_indexnow_auto_submit**
> IndexNowStatusResponse set_indexnow_auto_submit(index_now_set_auto_submit_request)

Set Indexnow Auto Submit

Toggle added-URL automatic submission.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.index_now_set_auto_submit_request import IndexNowSetAutoSubmitRequest
from flowhunt.models.index_now_status_response import IndexNowStatusResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    index_now_set_auto_submit_request = flowhunt.IndexNowSetAutoSubmitRequest() # IndexNowSetAutoSubmitRequest | 

    try:
        # Set Indexnow Auto Submit
        api_response = api_instance.set_indexnow_auto_submit(index_now_set_auto_submit_request)
        print("The response of AmICitedBingWebmasterToolsApi->set_indexnow_auto_submit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->set_indexnow_auto_submit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index_now_set_auto_submit_request** | [**IndexNowSetAutoSubmitRequest**](IndexNowSetAutoSubmitRequest.md)|  | 

### Return type

[**IndexNowStatusResponse**](IndexNowStatusResponse.md)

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

# **set_indexnow_key**
> IndexNowStatusResponse set_indexnow_key(index_now_set_key_request)

Set Indexnow Key

Validate and store a caller-provided key.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.index_now_set_key_request import IndexNowSetKeyRequest
from flowhunt.models.index_now_status_response import IndexNowStatusResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    index_now_set_key_request = flowhunt.IndexNowSetKeyRequest() # IndexNowSetKeyRequest | 

    try:
        # Set Indexnow Key
        api_response = api_instance.set_indexnow_key(index_now_set_key_request)
        print("The response of AmICitedBingWebmasterToolsApi->set_indexnow_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->set_indexnow_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index_now_set_key_request** | [**IndexNowSetKeyRequest**](IndexNowSetKeyRequest.md)|  | 

### Return type

[**IndexNowStatusResponse**](IndexNowStatusResponse.md)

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

# **submit_bing_wmt_url**
> BingWMTURLSubmissionResponse submit_bing_wmt_url(bing_wmturl_submission_request)

Submit Bing Wmt Url

Submit one URL to the mapped Bing site.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.bing_wmturl_submission_request import BingWMTURLSubmissionRequest
from flowhunt.models.bing_wmturl_submission_response import BingWMTURLSubmissionResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    bing_wmturl_submission_request = flowhunt.BingWMTURLSubmissionRequest() # BingWMTURLSubmissionRequest | 

    try:
        # Submit Bing Wmt Url
        api_response = api_instance.submit_bing_wmt_url(bing_wmturl_submission_request)
        print("The response of AmICitedBingWebmasterToolsApi->submit_bing_wmt_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->submit_bing_wmt_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bing_wmturl_submission_request** | [**BingWMTURLSubmissionRequest**](BingWMTURLSubmissionRequest.md)|  | 

### Return type

[**BingWMTURLSubmissionResponse**](BingWMTURLSubmissionResponse.md)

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

# **submit_bing_wmt_url_batch**
> BingWMTURLSubmissionResponse submit_bing_wmt_url_batch(bing_wmt_batch_url_submission_request)

Submit Bing Wmt Url Batch

Submit one URL batch to the mapped Bing site.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.bing_wmt_batch_url_submission_request import BingWMTBatchURLSubmissionRequest
from flowhunt.models.bing_wmturl_submission_response import BingWMTURLSubmissionResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    bing_wmt_batch_url_submission_request = flowhunt.BingWMTBatchURLSubmissionRequest() # BingWMTBatchURLSubmissionRequest | 

    try:
        # Submit Bing Wmt Url Batch
        api_response = api_instance.submit_bing_wmt_url_batch(bing_wmt_batch_url_submission_request)
        print("The response of AmICitedBingWebmasterToolsApi->submit_bing_wmt_url_batch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->submit_bing_wmt_url_batch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bing_wmt_batch_url_submission_request** | [**BingWMTBatchURLSubmissionRequest**](BingWMTBatchURLSubmissionRequest.md)|  | 

### Return type

[**BingWMTURLSubmissionResponse**](BingWMTURLSubmissionResponse.md)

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

# **submit_indexnow_urls**
> IndexNowSubmitResponse submit_indexnow_urls(index_now_submit_request)

Submit Indexnow Urls

Submit one bounded domain-owned URL batch.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.index_now_submit_request import IndexNowSubmitRequest
from flowhunt.models.index_now_submit_response import IndexNowSubmitResponse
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    index_now_submit_request = flowhunt.IndexNowSubmitRequest() # IndexNowSubmitRequest | 

    try:
        # Submit Indexnow Urls
        api_response = api_instance.submit_indexnow_urls(index_now_submit_request)
        print("The response of AmICitedBingWebmasterToolsApi->submit_indexnow_urls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->submit_indexnow_urls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index_now_submit_request** | [**IndexNowSubmitRequest**](IndexNowSubmitRequest.md)|  | 

### Return type

[**IndexNowSubmitResponse**](IndexNowSubmitResponse.md)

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

# **verify_indexnow_key_file**
> IndexNowKeyFileResponse verify_indexnow_key_file(index_now_scoped_request)

Verify Indexnow Key File

Re-read the domain's key file and report whether it proves ownership.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.index_now_key_file_response import IndexNowKeyFileResponse
from flowhunt.models.index_now_scoped_request import IndexNowScopedRequest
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
    api_instance = flowhunt.AmICitedBingWebmasterToolsApi(api_client)
    index_now_scoped_request = flowhunt.IndexNowScopedRequest() # IndexNowScopedRequest | 

    try:
        # Verify Indexnow Key File
        api_response = api_instance.verify_indexnow_key_file(index_now_scoped_request)
        print("The response of AmICitedBingWebmasterToolsApi->verify_indexnow_key_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBingWebmasterToolsApi->verify_indexnow_key_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index_now_scoped_request** | [**IndexNowScopedRequest**](IndexNowScopedRequest.md)|  | 

### Return type

[**IndexNowKeyFileResponse**](IndexNowKeyFileResponse.md)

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

