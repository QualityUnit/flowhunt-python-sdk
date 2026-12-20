# flowhunt.AmICitedGoogleSearchConsoleApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_gsc_sitemap**](AmICitedGoogleSearchConsoleApi.md#delete_gsc_sitemap) | **DELETE** /v2/amicited/google-search-platform/sitemaps | Delete Gsc Sitemap
[**get_gsc_advanced_report**](AmICitedGoogleSearchConsoleApi.md#get_gsc_advanced_report) | **GET** /v2/amicited/google-search-platform/advanced | Get Gsc Advanced Report
[**get_gsc_countries**](AmICitedGoogleSearchConsoleApi.md#get_gsc_countries) | **GET** /v2/amicited/google-search-platform/countries | Get Gsc Countries
[**get_gsc_country_insights**](AmICitedGoogleSearchConsoleApi.md#get_gsc_country_insights) | **GET** /v2/amicited/google-search-platform/countries/insights | Get Gsc Country Insights
[**get_gsc_devices**](AmICitedGoogleSearchConsoleApi.md#get_gsc_devices) | **GET** /v2/amicited/google-search-platform/devices | Get Gsc Devices
[**get_gsc_directories**](AmICitedGoogleSearchConsoleApi.md#get_gsc_directories) | **GET** /v2/amicited/google-search-platform/directories | Get Gsc Directories
[**get_gsc_hourly_insight**](AmICitedGoogleSearchConsoleApi.md#get_gsc_hourly_insight) | **GET** /v2/amicited/google-search-platform/hourly-insights | Get Gsc Hourly Insight
[**get_gsc_index_coverage**](AmICitedGoogleSearchConsoleApi.md#get_gsc_index_coverage) | **GET** /v2/amicited/google-search-platform/index-coverage | Get Gsc Index Coverage
[**get_gsc_overview**](AmICitedGoogleSearchConsoleApi.md#get_gsc_overview) | **GET** /v2/amicited/google-search-platform/overview | Get Gsc Overview
[**get_gsc_pages**](AmICitedGoogleSearchConsoleApi.md#get_gsc_pages) | **GET** /v2/amicited/google-search-platform/pages | Get Gsc Pages
[**get_gsc_queries**](AmICitedGoogleSearchConsoleApi.md#get_gsc_queries) | **GET** /v2/amicited/google-search-platform/queries | Get Gsc Queries
[**inspect_gsc_url**](AmICitedGoogleSearchConsoleApi.md#inspect_gsc_url) | **POST** /v2/amicited/google-search-platform/url-inspection | Inspect Gsc Url
[**list_gsc_sitemaps**](AmICitedGoogleSearchConsoleApi.md#list_gsc_sitemaps) | **GET** /v2/amicited/google-search-platform/sitemaps | List Gsc Sitemaps
[**request_gsc_indexing**](AmICitedGoogleSearchConsoleApi.md#request_gsc_indexing) | **POST** /v2/amicited/google-search-platform/indexing | Request Gsc Indexing
[**request_gsc_indexing_batch**](AmICitedGoogleSearchConsoleApi.md#request_gsc_indexing_batch) | **POST** /v2/amicited/google-search-platform/indexing/batch | Request Gsc Indexing Batch
[**set_gsc_auto_indexing**](AmICitedGoogleSearchConsoleApi.md#set_gsc_auto_indexing) | **PATCH** /v2/amicited/google-search-platform/auto-indexing | Set Gsc Auto Indexing
[**submit_gsc_sitemap**](AmICitedGoogleSearchConsoleApi.md#submit_gsc_sitemap) | **POST** /v2/amicited/google-search-platform/sitemaps | Submit Gsc Sitemap
[**validate_gsc_url_schema**](AmICitedGoogleSearchConsoleApi.md#validate_gsc_url_schema) | **POST** /v2/amicited/google-search-platform/schema-validation | Validate Gsc Url Schema


# **delete_gsc_sitemap**
> Dict[str, object] delete_gsc_sitemap(gsc_sitemap_request)

Delete Gsc Sitemap

Delete a sitemap from the mapped GSC property.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_sitemap_request import GSCSitemapRequest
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gsc_sitemap_request = flowhunt.GSCSitemapRequest() # GSCSitemapRequest | 

    try:
        # Delete Gsc Sitemap
        api_response = api_instance.delete_gsc_sitemap(gsc_sitemap_request)
        print("The response of AmICitedGoogleSearchConsoleApi->delete_gsc_sitemap:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->delete_gsc_sitemap: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gsc_sitemap_request** | [**GSCSitemapRequest**](GSCSitemapRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **get_gsc_advanced_report**
> GSCAdvancedReportResponse get_gsc_advanced_report(domain_id, start_date, end_date, mode, workspace_id, countries=countries, devices=devices)

Get Gsc Advanced Report

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_advanced_report_response import GSCAdvancedReportResponse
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    mode = 'mode_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    countries = ['countries_example'] # List[str] |  (optional)
    devices = ['devices_example'] # List[str] |  (optional)

    try:
        # Get Gsc Advanced Report
        api_response = api_instance.get_gsc_advanced_report(domain_id, start_date, end_date, mode, workspace_id, countries=countries, devices=devices)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_advanced_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_advanced_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **mode** | **str**|  | 
 **workspace_id** | **str**|  | 
 **countries** | [**List[str]**](str.md)|  | [optional] 
 **devices** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**GSCAdvancedReportResponse**](GSCAdvancedReportResponse.md)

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

# **get_gsc_countries**
> GSCGroupedResponse get_gsc_countries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Countries

Return a filtered and sorted country-grain GSC report page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_grouped_response import GSCGroupedResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Countries
        api_response = api_instance.get_gsc_countries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_countries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_countries: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCGroupedResponse**](GSCGroupedResponse.md)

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

# **get_gsc_country_insights**
> GSCCountryInsightsResponse get_gsc_country_insights(workspace_id, domain_id, start_date, end_date)

Get Gsc Country Insights

Return market insights, the country × device matrix and shop orders.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_country_insights_response import GSCCountryInsightsResponse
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 

    try:
        # Get Gsc Country Insights
        api_response = api_instance.get_gsc_country_insights(workspace_id, domain_id, start_date, end_date)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_country_insights:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_country_insights: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 

### Return type

[**GSCCountryInsightsResponse**](GSCCountryInsightsResponse.md)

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

# **get_gsc_devices**
> GSCGroupedResponse get_gsc_devices(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Devices

Return a filtered and sorted device-grain GSC report page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_grouped_response import GSCGroupedResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Devices
        api_response = api_instance.get_gsc_devices(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_devices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_devices: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCGroupedResponse**](GSCGroupedResponse.md)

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

# **get_gsc_directories**
> GSCGroupedResponse get_gsc_directories(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Directories

Return the immediate child directories of `directory`, with their totals.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_grouped_response import GSCGroupedResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Directories
        api_response = api_instance.get_gsc_directories(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_directories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_directories: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCGroupedResponse**](GSCGroupedResponse.md)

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

# **get_gsc_hourly_insight**
> ResponseGetGscHourlyInsight get_gsc_hourly_insight(domain_id, start_date, end_date, report, workspace_id, countries=countries, devices=devices, timezone=timezone, model=model, window_hours=window_hours)

Get Gsc Hourly Insight

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_hourly_insight import GscHourlyInsight
from flowhunt.models.response_get_gsc_hourly_insight import ResponseGetGscHourlyInsight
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    report = flowhunt.GscHourlyInsight() # GscHourlyInsight | 
    workspace_id = 'workspace_id_example' # str | 
    countries = ['countries_example'] # List[str] |  (optional)
    devices = ['devices_example'] # List[str] |  (optional)
    timezone = 'UTC' # str |  (optional) (default to 'UTC')
    model = last_touch # str |  (optional) (default to last_touch)
    window_hours = 24 # int |  (optional) (default to 24)

    try:
        # Get Gsc Hourly Insight
        api_response = api_instance.get_gsc_hourly_insight(domain_id, start_date, end_date, report, workspace_id, countries=countries, devices=devices, timezone=timezone, model=model, window_hours=window_hours)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_hourly_insight:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_hourly_insight: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **report** | [**GscHourlyInsight**](.md)|  | 
 **workspace_id** | **str**|  | 
 **countries** | [**List[str]**](str.md)|  | [optional] 
 **devices** | [**List[str]**](str.md)|  | [optional] 
 **timezone** | **str**|  | [optional] [default to &#39;UTC&#39;]
 **model** | **str**|  | [optional] [default to last_touch]
 **window_hours** | **int**|  | [optional] [default to 24]

### Return type

[**ResponseGetGscHourlyInsight**](ResponseGetGscHourlyInsight.md)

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

# **get_gsc_index_coverage**
> GSCIndexCoverageResponse get_gsc_index_coverage(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Index Coverage

Return Google's index verdict for the property's busiest pages.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_index_coverage_response import GSCIndexCoverageResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Index Coverage
        api_response = api_instance.get_gsc_index_coverage(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_index_coverage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_index_coverage: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCIndexCoverageResponse**](GSCIndexCoverageResponse.md)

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

# **get_gsc_overview**
> GSCOverviewResponse get_gsc_overview(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Overview

Return GSC totals and daily trends for current and comparison periods.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_overview_response import GSCOverviewResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Overview
        api_response = api_instance.get_gsc_overview(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_overview: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCOverviewResponse**](GSCOverviewResponse.md)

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

# **get_gsc_pages**
> GSCGroupedResponse get_gsc_pages(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Pages

Return a filtered and sorted page-grain GSC report page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_grouped_response import GSCGroupedResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Pages
        api_response = api_instance.get_gsc_pages(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_pages: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCGroupedResponse**](GSCGroupedResponse.md)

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

# **get_gsc_queries**
> GSCGroupedResponse get_gsc_queries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Gsc Queries

Return a filtered and sorted query-grain GSC report page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.gsc_grouped_response import GSCGroupedResponse
from flowhunt.models.gsc_surface import GSCSurface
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    surface = flowhunt.GSCSurface() # GSCSurface |  (optional)
    group = flowhunt.OrganicSearchGroup() # OrganicSearchGroup |  (optional)
    search = 'search_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    country = 'country_example' # str |  (optional)
    directory = '/' # str |  (optional) (default to '/')
    min_impressions = 0 # int |  (optional) (default to 0)
    position_min = 3.4 # float |  (optional)
    position_max = 3.4 # float |  (optional)
    sort_by = flowhunt.OrganicSearchSort() # OrganicSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Gsc Queries
        api_response = api_instance.get_gsc_queries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, surface=surface, group=group, search=search, page=page, query=query, country=country, directory=directory, min_impressions=min_impressions, position_min=position_min, position_max=position_max, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGoogleSearchConsoleApi->get_gsc_queries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->get_gsc_queries: %s\n" % e)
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
 **surface** | [**GSCSurface**](.md)|  | [optional] 
 **group** | [**OrganicSearchGroup**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **country** | **str**|  | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **min_impressions** | **int**|  | [optional] [default to 0]
 **position_min** | **float**|  | [optional] 
 **position_max** | **float**|  | [optional] 
 **sort_by** | [**OrganicSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GSCGroupedResponse**](GSCGroupedResponse.md)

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

# **inspect_gsc_url**
> Dict[str, object] inspect_gsc_url(gscurl_inspection_request)

Inspect Gsc Url

Inspect a URL live against the mapped GSC property.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gscurl_inspection_request import GSCURLInspectionRequest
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gscurl_inspection_request = flowhunt.GSCURLInspectionRequest() # GSCURLInspectionRequest | 

    try:
        # Inspect Gsc Url
        api_response = api_instance.inspect_gsc_url(gscurl_inspection_request)
        print("The response of AmICitedGoogleSearchConsoleApi->inspect_gsc_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->inspect_gsc_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gscurl_inspection_request** | [**GSCURLInspectionRequest**](GSCURLInspectionRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **list_gsc_sitemaps**
> GSCSitemapsResponse list_gsc_sitemaps(workspace_id, domain_id)

List Gsc Sitemaps

List live sitemaps for the mapped GSC property.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_sitemaps_response import GSCSitemapsResponse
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # List Gsc Sitemaps
        api_response = api_instance.list_gsc_sitemaps(workspace_id, domain_id)
        print("The response of AmICitedGoogleSearchConsoleApi->list_gsc_sitemaps:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->list_gsc_sitemaps: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**GSCSitemapsResponse**](GSCSitemapsResponse.md)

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

# **request_gsc_indexing**
> Dict[str, object] request_gsc_indexing(gsc_indexing_request)

Request Gsc Indexing

Submit one URL notification to Google's Indexing API.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_indexing_request import GSCIndexingRequest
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gsc_indexing_request = flowhunt.GSCIndexingRequest() # GSCIndexingRequest | 

    try:
        # Request Gsc Indexing
        api_response = api_instance.request_gsc_indexing(gsc_indexing_request)
        print("The response of AmICitedGoogleSearchConsoleApi->request_gsc_indexing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->request_gsc_indexing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gsc_indexing_request** | [**GSCIndexingRequest**](GSCIndexingRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **request_gsc_indexing_batch**
> GSCBatchIndexingResponse request_gsc_indexing_batch(gsc_batch_indexing_request)

Request Gsc Indexing Batch

Submit a bounded URL notification batch to Google's Indexing API.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_batch_indexing_request import GSCBatchIndexingRequest
from flowhunt.models.gsc_batch_indexing_response import GSCBatchIndexingResponse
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gsc_batch_indexing_request = flowhunt.GSCBatchIndexingRequest() # GSCBatchIndexingRequest | 

    try:
        # Request Gsc Indexing Batch
        api_response = api_instance.request_gsc_indexing_batch(gsc_batch_indexing_request)
        print("The response of AmICitedGoogleSearchConsoleApi->request_gsc_indexing_batch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->request_gsc_indexing_batch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gsc_batch_indexing_request** | [**GSCBatchIndexingRequest**](GSCBatchIndexingRequest.md)|  | 

### Return type

[**GSCBatchIndexingResponse**](GSCBatchIndexingResponse.md)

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

# **set_gsc_auto_indexing**
> AmICitedPlatformConnectionResponse set_gsc_auto_indexing(gsc_set_auto_indexing_request)

Set Gsc Auto Indexing

Toggle automatic indexing of the domain's new and changed URLs.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_connection_response import AmICitedPlatformConnectionResponse
from flowhunt.models.gsc_set_auto_indexing_request import GSCSetAutoIndexingRequest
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gsc_set_auto_indexing_request = flowhunt.GSCSetAutoIndexingRequest() # GSCSetAutoIndexingRequest | 

    try:
        # Set Gsc Auto Indexing
        api_response = api_instance.set_gsc_auto_indexing(gsc_set_auto_indexing_request)
        print("The response of AmICitedGoogleSearchConsoleApi->set_gsc_auto_indexing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->set_gsc_auto_indexing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gsc_set_auto_indexing_request** | [**GSCSetAutoIndexingRequest**](GSCSetAutoIndexingRequest.md)|  | 

### Return type

[**AmICitedPlatformConnectionResponse**](AmICitedPlatformConnectionResponse.md)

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

# **submit_gsc_sitemap**
> Dict[str, object] submit_gsc_sitemap(gsc_sitemap_request)

Submit Gsc Sitemap

Submit a sitemap to the mapped GSC property.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gsc_sitemap_request import GSCSitemapRequest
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gsc_sitemap_request = flowhunt.GSCSitemapRequest() # GSCSitemapRequest | 

    try:
        # Submit Gsc Sitemap
        api_response = api_instance.submit_gsc_sitemap(gsc_sitemap_request)
        print("The response of AmICitedGoogleSearchConsoleApi->submit_gsc_sitemap:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->submit_gsc_sitemap: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gsc_sitemap_request** | [**GSCSitemapRequest**](GSCSitemapRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **validate_gsc_url_schema**
> Dict[str, object] validate_gsc_url_schema(gscurl_inspection_request)

Validate Gsc Url Schema

Read the structured data one URL of the mapped property publishes.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.gscurl_inspection_request import GSCURLInspectionRequest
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
    api_instance = flowhunt.AmICitedGoogleSearchConsoleApi(api_client)
    gscurl_inspection_request = flowhunt.GSCURLInspectionRequest() # GSCURLInspectionRequest | 

    try:
        # Validate Gsc Url Schema
        api_response = api_instance.validate_gsc_url_schema(gscurl_inspection_request)
        print("The response of AmICitedGoogleSearchConsoleApi->validate_gsc_url_schema:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGoogleSearchConsoleApi->validate_gsc_url_schema: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gscurl_inspection_request** | [**GSCURLInspectionRequest**](GSCURLInspectionRequest.md)|  | 

### Return type

**Dict[str, object]**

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

