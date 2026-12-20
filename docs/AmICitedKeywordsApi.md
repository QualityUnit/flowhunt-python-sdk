# flowhunt.AmICitedKeywordsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ai_keyword_search_volume**](AmICitedKeywordsApi.md#ai_keyword_search_volume) | **POST** /v2/amicited/keywords/ai-search-volume | Ai Keyword Search Volume
[**get_ai_keyword_search_volume**](AmICitedKeywordsApi.md#get_ai_keyword_search_volume) | **GET** /v2/amicited/keywords/ai-search-volume/{request_id} | Get Ai Keyword Search Volume
[**get_unified_keywords**](AmICitedKeywordsApi.md#get_unified_keywords) | **GET** /v2/amicited/keywords/unified | Get Unified Keywords
[**ranked_keywords_for_url**](AmICitedKeywordsApi.md#ranked_keywords_for_url) | **POST** /v2/amicited/keywords/ranked-for-url | Ranked Keywords For Url


# **ai_keyword_search_volume**
> AmICitedAiKeywordVolumesResponse ai_keyword_search_volume(workspace_id, am_i_cited_ai_keyword_volume_request)

Ai Keyword Search Volume

Queue up to 1,000 AI keyword-demand phrases and return a request ID.

Globally deduplicated batches flush at 1,000 distinct phrases or after one
hour. Cache hits are free; live work uses the workspace owner's current
quota or credit pricing when vendor spend begins. Poll the returned ID.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ai_keyword_volume_request import AmICitedAiKeywordVolumeRequest
from flowhunt.models.am_i_cited_ai_keyword_volumes_response import AmICitedAiKeywordVolumesResponse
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
    api_instance = flowhunt.AmICitedKeywordsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_ai_keyword_volume_request = flowhunt.AmICitedAiKeywordVolumeRequest() # AmICitedAiKeywordVolumeRequest | 

    try:
        # Ai Keyword Search Volume
        api_response = api_instance.ai_keyword_search_volume(workspace_id, am_i_cited_ai_keyword_volume_request)
        print("The response of AmICitedKeywordsApi->ai_keyword_search_volume:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordsApi->ai_keyword_search_volume: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_ai_keyword_volume_request** | [**AmICitedAiKeywordVolumeRequest**](AmICitedAiKeywordVolumeRequest.md)|  | 

### Return type

[**AmICitedAiKeywordVolumesResponse**](AmICitedAiKeywordVolumesResponse.md)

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

# **get_ai_keyword_search_volume**
> AmICitedAiKeywordVolumesResponse get_ai_keyword_search_volume(request_id, workspace_id)

Get Ai Keyword Search Volume

Poll a queued AI keyword-volume request owned by this workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ai_keyword_volumes_response import AmICitedAiKeywordVolumesResponse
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
    api_instance = flowhunt.AmICitedKeywordsApi(api_client)
    request_id = 'request_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Ai Keyword Search Volume
        api_response = api_instance.get_ai_keyword_search_volume(request_id, workspace_id)
        print("The response of AmICitedKeywordsApi->get_ai_keyword_search_volume:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordsApi->get_ai_keyword_search_volume: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedAiKeywordVolumesResponse**](AmICitedAiKeywordVolumesResponse.md)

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

# **get_unified_keywords**
> AmICitedUnifiedKeywordsResponse get_unified_keywords(start_date, end_date, workspace_id, domain_id, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, brand_segment=brand_segment, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit, organic_window=organic_window, organic_comparison_window=organic_comparison_window)

Get Unified Keywords

Return one page of the unified cross-channel keyword table.

One row per (keyword, country, device) carrying every connected platform's
organic, paid and search-term metrics side by side, so a cross-channel
report is a filter rather than a three-way join.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_unified_keywords_response import AmICitedUnifiedKeywordsResponse
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.brand_segment import BrandSegment
from flowhunt.models.demand_keyword_sort import DemandKeywordSort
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
    api_instance = flowhunt.AmICitedKeywordsApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date | First day of the comparison window (optional)
    comparison_end_date = '2013-10-20' # date | Last day of the comparison window, inclusive (optional)
    brand_segment = flowhunt.BrandSegment() # BrandSegment |  (optional)
    sort_by = flowhunt.DemandKeywordSort() # DemandKeywordSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)
    organic_window = ['organic_window_example'] # List[str] |  (optional)
    organic_comparison_window = ['organic_comparison_window_example'] # List[str] |  (optional)

    try:
        # Get Unified Keywords
        api_response = api_instance.get_unified_keywords(start_date, end_date, workspace_id, domain_id, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, brand_segment=brand_segment, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit, organic_window=organic_window, organic_comparison_window=organic_comparison_window)
        print("The response of AmICitedKeywordsApi->get_unified_keywords:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordsApi->get_unified_keywords: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **comparison_start_date** | **date**| First day of the comparison window | [optional] 
 **comparison_end_date** | **date**| Last day of the comparison window, inclusive | [optional] 
 **brand_segment** | [**BrandSegment**](.md)|  | [optional] 
 **sort_by** | [**DemandKeywordSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]
 **organic_window** | [**List[str]**](str.md)|  | [optional] 
 **organic_comparison_window** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AmICitedUnifiedKeywordsResponse**](AmICitedUnifiedKeywordsResponse.md)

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

# **ranked_keywords_for_url**
> AmICitedRankedKeywordsResponse ranked_keywords_for_url(workspace_id, am_i_cited_ranked_keywords_request)

Ranked Keywords For Url

Return the top keywords a URL's domain ranks for in Google organic.

Cache-first (shared across tenants) and best-effort credit-charged on a live
lookup. On any DataForSEO failure returns 502 so the client can fall back to
adding the competitor / entering prompts manually.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ranked_keywords_request import AmICitedRankedKeywordsRequest
from flowhunt.models.am_i_cited_ranked_keywords_response import AmICitedRankedKeywordsResponse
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
    api_instance = flowhunt.AmICitedKeywordsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_ranked_keywords_request = flowhunt.AmICitedRankedKeywordsRequest() # AmICitedRankedKeywordsRequest | 

    try:
        # Ranked Keywords For Url
        api_response = api_instance.ranked_keywords_for_url(workspace_id, am_i_cited_ranked_keywords_request)
        print("The response of AmICitedKeywordsApi->ranked_keywords_for_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordsApi->ranked_keywords_for_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_ranked_keywords_request** | [**AmICitedRankedKeywordsRequest**](AmICitedRankedKeywordsRequest.md)|  | 

### Return type

[**AmICitedRankedKeywordsResponse**](AmICitedRankedKeywordsResponse.md)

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

