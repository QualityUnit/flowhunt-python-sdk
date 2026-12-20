# flowhunt.AmICitedAnalyticsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**compare_url_citation_analysis**](AmICitedAnalyticsApi.md#compare_url_citation_analysis) | **POST** /v2/amicited/analytics/prompt-citation-analysis/compare | Compare Url Citation Analysis
[**get_citations_timeseries**](AmICitedAnalyticsApi.md#get_citations_timeseries) | **GET** /v2/amicited/analytics/citations-timeseries | Get Citations Timeseries
[**get_dashboard_metrics**](AmICitedAnalyticsApi.md#get_dashboard_metrics) | **GET** /v2/amicited/analytics/dashboard-metrics | Get Dashboard Metrics
[**get_domain_semantic_map**](AmICitedAnalyticsApi.md#get_domain_semantic_map) | **GET** /v2/amicited/analytics/domain-semantic-map | Get Domain Semantic Map
[**get_domain_semantic_map_status**](AmICitedAnalyticsApi.md#get_domain_semantic_map_status) | **GET** /v2/amicited/analytics/domain-semantic-map/status | Get Domain Semantic Map Status
[**get_observed_ads**](AmICitedAnalyticsApi.md#get_observed_ads) | **GET** /v2/amicited/analytics/observed-ads | Get Observed Ads
[**get_prompt_citation_analysis**](AmICitedAnalyticsApi.md#get_prompt_citation_analysis) | **GET** /v2/amicited/analytics/prompt-citation-analysis | Get Prompt Citation Analysis
[**get_prompt_citation_report**](AmICitedAnalyticsApi.md#get_prompt_citation_report) | **GET** /v2/amicited/analytics/prompt-citation-analysis/report | Get Prompt Citation Report
[**get_prompt_cited_page_changes**](AmICitedAnalyticsApi.md#get_prompt_cited_page_changes) | **GET** /v2/amicited/analytics/prompt-cited-page-changes | Get Prompt Cited Page Changes
[**get_prompt_detail**](AmICitedAnalyticsApi.md#get_prompt_detail) | **GET** /v2/amicited/analytics/prompt-detail | Get Prompt Detail
[**get_prompt_response_history**](AmICitedAnalyticsApi.md#get_prompt_response_history) | **GET** /v2/amicited/analytics/prompt-response-history | Get Prompt Response History
[**get_prompt_semantic_map**](AmICitedAnalyticsApi.md#get_prompt_semantic_map) | **GET** /v2/amicited/analytics/prompt-semantic-map | Get Prompt Semantic Map
[**get_prompt_semantic_map_status**](AmICitedAnalyticsApi.md#get_prompt_semantic_map_status) | **GET** /v2/amicited/analytics/prompt-semantic-map/status | Get Prompt Semantic Map Status
[**get_prompts_metrics**](AmICitedAnalyticsApi.md#get_prompts_metrics) | **GET** /v2/amicited/analytics/prompts-metrics | Get Prompts Metrics
[**get_setup_status**](AmICitedAnalyticsApi.md#get_setup_status) | **GET** /v2/amicited/analytics/setup-status | Get Setup Status
[**get_shopping_metrics**](AmICitedAnalyticsApi.md#get_shopping_metrics) | **GET** /v2/amicited/analytics/shopping | Get Shopping Metrics
[**get_source_detail**](AmICitedAnalyticsApi.md#get_source_detail) | **GET** /v2/amicited/analytics/source-detail | Get Source Detail
[**get_source_groups**](AmICitedAnalyticsApi.md#get_source_groups) | **GET** /v2/amicited/analytics/sources-metrics/groups | Get Source Groups
[**get_source_urls**](AmICitedAnalyticsApi.md#get_source_urls) | **GET** /v2/amicited/analytics/sources-metrics/urls | Get Source Urls
[**get_sources_metrics**](AmICitedAnalyticsApi.md#get_sources_metrics) | **GET** /v2/amicited/analytics/sources-metrics | Get Sources Metrics
[**list_prompt_citation_reports**](AmICitedAnalyticsApi.md#list_prompt_citation_reports) | **GET** /v2/amicited/analytics/prompt-citation-analysis/reports | List Prompt Citation Reports
[**regenerate_domain_semantic_map**](AmICitedAnalyticsApi.md#regenerate_domain_semantic_map) | **POST** /v2/amicited/analytics/domain-semantic-map/regenerate | Regenerate Domain Semantic Map
[**regenerate_prompt_semantic_map**](AmICitedAnalyticsApi.md#regenerate_prompt_semantic_map) | **POST** /v2/amicited/analytics/prompt-semantic-map/regenerate | Regenerate Prompt Semantic Map


# **compare_url_citation_analysis**
> CompareUrlResponse compare_url_citation_analysis(compare_url_request)

Compare Url Citation Analysis

Crawl + embed an arbitrary URL and compare it to a prompt's cited cloud
(#6431, Deliverable B — the standalone "Compare any URL" report).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.compare_url_request import CompareUrlRequest
from flowhunt.models.compare_url_response import CompareUrlResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    compare_url_request = flowhunt.CompareUrlRequest() # CompareUrlRequest | 

    try:
        # Compare Url Citation Analysis
        api_response = api_instance.compare_url_citation_analysis(compare_url_request)
        print("The response of AmICitedAnalyticsApi->compare_url_citation_analysis:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->compare_url_citation_analysis: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **compare_url_request** | [**CompareUrlRequest**](CompareUrlRequest.md)|  | 

### Return type

[**CompareUrlResponse**](CompareUrlResponse.md)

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

# **get_citations_timeseries**
> AmICitedCitationsTimeseriesResponse get_citations_timeseries(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, top_n=top_n, provider=provider, country=country, tag_id=tag_id)

Get Citations Timeseries

Per-day citation share for the brand-domain + top-N other cited sources.

This is the data feed for the "visibility-over-time" chart on the
dashboard. We use citation share as a visibility proxy because FlowHunt
doesn't ingest scraped AI responses with brand-mention extraction (the
way ai-tracker does via Elasticsearch); citations are the most faithful
signal we have in ``amicited_sources``.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_citations_timeseries_response import AmICitedCitationsTimeseriesResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    top_n = 5 # int | How many of the top-cited source domains to include alongside the brand's own domain. (optional) (default to 5)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)

    try:
        # Get Citations Timeseries
        api_response = api_instance.get_citations_timeseries(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, top_n=top_n, provider=provider, country=country, tag_id=tag_id)
        print("The response of AmICitedAnalyticsApi->get_citations_timeseries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_citations_timeseries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **top_n** | **int**| How many of the top-cited source domains to include alongside the brand&#39;s own domain. | [optional] [default to 5]
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 

### Return type

[**AmICitedCitationsTimeseriesResponse**](AmICitedCitationsTimeseriesResponse.md)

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

# **get_dashboard_metrics**
> AmICitedDashboardMetricsResponse get_dashboard_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, recent_limit=recent_limit, provider=provider, country=country, tag_id=tag_id)

Get Dashboard Metrics

Full metric payload for the redesigned AmICited dashboard.

One round-trip returns every figure the dashboard renders, all computed
from real data (Elasticsearch citations + Postgres prompts/response-usage):
KPIs with period-over-period deltas, provider/platform breakdown, the
citation-share-over-time series, top cited sources, competitor share of
voice, a per-prompt panel, recent brand citations, and the 48h visibility
ribbon. Sentiment is intentionally omitted (no text-level signal yet).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_dashboard_metrics_response import AmICitedDashboardMetricsResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to summarise
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    recent_limit = 8 # int |  (optional) (default to 8)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)

    try:
        # Get Dashboard Metrics
        api_response = api_instance.get_dashboard_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, recent_limit=recent_limit, provider=provider, country=country, tag_id=tag_id)
        print("The response of AmICitedAnalyticsApi->get_dashboard_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_dashboard_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to summarise | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **recent_limit** | **int**|  | [optional] [default to 8]
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 

### Return type

[**AmICitedDashboardMetricsResponse**](AmICitedDashboardMetricsResponse.md)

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

# **get_domain_semantic_map**
> DomainSemanticMapResponse get_domain_semantic_map(workspace_id, domain_id)

Get Domain Semantic Map

Return the domain-wide 2D semantic map: clustered prompts, their
fan-out queries, and cited page titles.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.domain_semantic_map_response import DomainSemanticMapResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to map

    try:
        # Get Domain Semantic Map
        api_response = api_instance.get_domain_semantic_map(workspace_id, domain_id)
        print("The response of AmICitedAnalyticsApi->get_domain_semantic_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_domain_semantic_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to map | 

### Return type

[**DomainSemanticMapResponse**](DomainSemanticMapResponse.md)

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

# **get_domain_semantic_map_status**
> DomainSemanticMapStatusResponse get_domain_semantic_map_status(workspace_id, domain_id)

Get Domain Semantic Map Status

Return only the domain map's generation status (cheap poll, no points).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.domain_semantic_map_status_response import DomainSemanticMapStatusResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to map

    try:
        # Get Domain Semantic Map Status
        api_response = api_instance.get_domain_semantic_map_status(workspace_id, domain_id)
        print("The response of AmICitedAnalyticsApi->get_domain_semantic_map_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_domain_semantic_map_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to map | 

### Return type

[**DomainSemanticMapStatusResponse**](DomainSemanticMapStatusResponse.md)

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

# **get_observed_ads**
> AmICitedObservedAdsResponse get_observed_ads(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, limit=limit)

Get Observed Ads

Sponsored placements competitors ran on this domain's tracked prompts.

Read from the ads stored with each scraped response (issue #7202), so it
needs no ad-platform integration — this is what our own scrapes observed.
Each occurrence carries the prompt it appeared on so the view can link back.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_observed_ads_response import AmICitedObservedAdsResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to report on
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    limit = 200 # int | Max ad occurrences. (optional) (default to 200)

    try:
        # Get Observed Ads
        api_response = api_instance.get_observed_ads(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, limit=limit)
        print("The response of AmICitedAnalyticsApi->get_observed_ads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_observed_ads: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to report on | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **limit** | **int**| Max ad occurrences. | [optional] [default to 200]

### Return type

[**AmICitedObservedAdsResponse**](AmICitedObservedAdsResponse.md)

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

# **get_prompt_citation_analysis**
> CitationAnalysisResponse get_prompt_citation_analysis(workspace_id, domain_id, prompt_id)

Get Prompt Citation Analysis

Semantic citation analysis of a prompt's cited sources (#6431, panel A).

Reads vectors already cached by the semantic-map pipeline; generate the
prompt's semantic map first to warm them.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.citation_analysis_response import CitationAnalysisResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain
    prompt_id = 'prompt_id_example' # str | Prompt to analyze

    try:
        # Get Prompt Citation Analysis
        api_response = api_instance.get_prompt_citation_analysis(workspace_id, domain_id, prompt_id)
        print("The response of AmICitedAnalyticsApi->get_prompt_citation_analysis:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_citation_analysis: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain | 
 **prompt_id** | **str**| Prompt to analyze | 

### Return type

[**CitationAnalysisResponse**](CitationAnalysisResponse.md)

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

# **get_prompt_citation_report**
> CompareUrlResponse get_prompt_citation_report(workspace_id, domain_id, prompt_id, url)

Get Prompt Citation Report

Load a previously stored Compare-any-URL report by its analyzed URL.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.compare_url_response import CompareUrlResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain
    prompt_id = 'prompt_id_example' # str | Prompt the report belongs to
    url = 'url_example' # str | The analyzed URL to load the stored report for

    try:
        # Get Prompt Citation Report
        api_response = api_instance.get_prompt_citation_report(workspace_id, domain_id, prompt_id, url)
        print("The response of AmICitedAnalyticsApi->get_prompt_citation_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_citation_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain | 
 **prompt_id** | **str**| Prompt the report belongs to | 
 **url** | **str**| The analyzed URL to load the stored report for | 

### Return type

[**CompareUrlResponse**](CompareUrlResponse.md)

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

# **get_prompt_cited_page_changes**
> AmICitedCitedPageChangesResponse get_prompt_cited_page_changes(workspace_id, domain_id, prompt_id, days=days, start_date=start_date, end_date=end_date)

Get Prompt Cited Page Changes

Content changes on the competitor pages AI answers cited for a prompt
in the window, each between the two measurements that found it, with the
page signals that moved most.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_cited_page_changes_response import AmICitedCitedPageChangesResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain the prompt belongs to
    prompt_id = 'prompt_id_example' # str | Prompt whose cited pages to read
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)

    try:
        # Get Prompt Cited Page Changes
        api_response = api_instance.get_prompt_cited_page_changes(workspace_id, domain_id, prompt_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedAnalyticsApi->get_prompt_cited_page_changes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_cited_page_changes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain the prompt belongs to | 
 **prompt_id** | **str**| Prompt whose cited pages to read | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 

### Return type

[**AmICitedCitedPageChangesResponse**](AmICitedCitedPageChangesResponse.md)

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

# **get_prompt_detail**
> AmICitedPromptDetailResponse get_prompt_detail(workspace_id, domain_id, prompt_id, days=days, start_date=start_date, end_date=end_date)

Get Prompt Detail

Per-prompt detail for the Prompts page detail view — the latest answer
and cited sources per provider, the brand-mention ranking, a
mentions-over-time trend, and headline totals (visibility, avg position,
citations, engines). All from real ES data; sentiment is omitted.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_detail_response import AmICitedPromptDetailResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain the prompt belongs to
    prompt_id = 'prompt_id_example' # str | Prompt to detail
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)

    try:
        # Get Prompt Detail
        api_response = api_instance.get_prompt_detail(workspace_id, domain_id, prompt_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedAnalyticsApi->get_prompt_detail:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_detail: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain the prompt belongs to | 
 **prompt_id** | **str**| Prompt to detail | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 

### Return type

[**AmICitedPromptDetailResponse**](AmICitedPromptDetailResponse.md)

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

# **get_prompt_response_history**
> AmICitedPromptResponseHistoryResponse get_prompt_response_history(workspace_id, domain_id, prompt_id, provider, days=days, start_date=start_date, end_date=end_date)

Get Prompt Response History

Browsable history of scraped AI answers for one (prompt, provider) over
the last ``days``, newest first. Feeds the prompt-detail response panel's
scrubbable timeline (issue #7002). ``GoogleSearch`` (raw SERP) is readable
here but stays excluded from aggregate citation metrics upstream.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_response_history_response import AmICitedPromptResponseHistoryResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain the prompt belongs to
    prompt_id = 'prompt_id_example' # str | Prompt to detail
    provider = 'provider_example' # str | AI engine whose answer history to browse (e.g. 'chatgpt', 'google_ai_overview', 'GoogleSearch').
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)

    try:
        # Get Prompt Response History
        api_response = api_instance.get_prompt_response_history(workspace_id, domain_id, prompt_id, provider, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedAnalyticsApi->get_prompt_response_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_response_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain the prompt belongs to | 
 **prompt_id** | **str**| Prompt to detail | 
 **provider** | **str**| AI engine whose answer history to browse (e.g. &#39;chatgpt&#39;, &#39;google_ai_overview&#39;, &#39;GoogleSearch&#39;). | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 

### Return type

[**AmICitedPromptResponseHistoryResponse**](AmICitedPromptResponseHistoryResponse.md)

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

# **get_prompt_semantic_map**
> SemanticMapResponse get_prompt_semantic_map(workspace_id, domain_id, prompt_id, days=days, start_date=start_date, end_date=end_date)

Get Prompt Semantic Map

Return a prompt's generated semantic scatter map.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.semantic_map_response import SemanticMapResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain
    prompt_id = 'prompt_id_example' # str | Prompt to map
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day (UTC) of a custom range; needs end_date (optional)
    end_date = '2013-10-20' # date | Last day (UTC) of a custom range of at most 3660 days; overrides days (optional)

    try:
        # Get Prompt Semantic Map
        api_response = api_instance.get_prompt_semantic_map(workspace_id, domain_id, prompt_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedAnalyticsApi->get_prompt_semantic_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_semantic_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain | 
 **prompt_id** | **str**| Prompt to map | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day (UTC) of a custom range; needs end_date | [optional] 
 **end_date** | **date**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] 

### Return type

[**SemanticMapResponse**](SemanticMapResponse.md)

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

# **get_prompt_semantic_map_status**
> SemanticMapStatusResponse get_prompt_semantic_map_status(workspace_id, domain_id, prompt_id)

Get Prompt Semantic Map Status

Return only a prompt map's generation status (cheap poll, no points).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.semantic_map_status_response import SemanticMapStatusResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain
    prompt_id = 'prompt_id_example' # str | Prompt to map

    try:
        # Get Prompt Semantic Map Status
        api_response = api_instance.get_prompt_semantic_map_status(workspace_id, domain_id, prompt_id)
        print("The response of AmICitedAnalyticsApi->get_prompt_semantic_map_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompt_semantic_map_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain | 
 **prompt_id** | **str**| Prompt to map | 

### Return type

[**SemanticMapStatusResponse**](SemanticMapStatusResponse.md)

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

# **get_prompts_metrics**
> AmICitedPromptsMetricsResponse get_prompts_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, search=search, limit=limit, offset=offset, status=status, schedule=schedule, collector=collector, article=article, intent=intent, prompt_id=prompt_id)

Get Prompts Metrics

Per-prompt metrics for the Prompts page — each tracked prompt's brand
citations, share of voice, engines, runs and rank, plus header stats and
the brand-voice share-of-voice list. All from real ES + PG data.

``prompts`` is one page of ``limit`` rows at ``offset`` and ``total``
counts every prompt the filters match. ``stats`` and ``sov`` describe the
whole query rather than the page: they ignore ``status`` / ``schedule`` /
``article`` / ``intent``, and they come back with the first page only, so
both are null whenever ``offset`` is above zero.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_schedule import AmICitedPromptSchedule
from flowhunt.models.am_i_cited_prompts_metrics_response import AmICitedPromptsMetricsResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to summarise
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)
    search = 'search_example' # str | Case-insensitive substring match on the prompt text. Omit or empty for no text filter. Stacks with the other filters. (optional)
    limit = 500 # int | How many prompt rows to return. Defaults to the whole set. (optional) (default to 500)
    offset = 0 # int | Row offset the page starts at. (optional) (default to 0)
    status = 'status_example' # str | Restrict the returned rows to one citation outcome ('cited', 'missing') or scrape-lifecycle state ('processing', 'failed'). Omit for all. Does not affect the header stats. (optional)
    schedule = flowhunt.AmICitedPromptSchedule() # AmICitedPromptSchedule | Restrict the returned rows to one scan cadence (e.g. 'daily'). Omit for all cadences. (optional)
    collector = 'collector_example' # str | Only prompts AmICited Desktop checks ('desktop') or the cloud checks ('cloud'). Omit for both. On prompts-metrics it narrows the rows, not the header stats. (optional)
    article = 'article_example' # str | Restrict the returned rows to the prompts that have already produced an article ('with') or have not produced one yet ('without'). Omit for both. Does not affect the header stats. (optional)
    intent = 'intent_example' # str | Restrict the returned rows to the prompts whose search intent is this one. A prompt nothing has labelled yet is excluded by any intent. Omit for every prompt. Does not affect the header stats. (optional)
    prompt_id = ['prompt_id_example'] # List[str] | Restrict the returned rows to these prompts (repeat the parameter for several). Omit for every prompt. Does not affect the header stats. (optional)

    try:
        # Get Prompts Metrics
        api_response = api_instance.get_prompts_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, search=search, limit=limit, offset=offset, status=status, schedule=schedule, collector=collector, article=article, intent=intent, prompt_id=prompt_id)
        print("The response of AmICitedAnalyticsApi->get_prompts_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_prompts_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to summarise | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 
 **search** | **str**| Case-insensitive substring match on the prompt text. Omit or empty for no text filter. Stacks with the other filters. | [optional] 
 **limit** | **int**| How many prompt rows to return. Defaults to the whole set. | [optional] [default to 500]
 **offset** | **int**| Row offset the page starts at. | [optional] [default to 0]
 **status** | **str**| Restrict the returned rows to one citation outcome (&#39;cited&#39;, &#39;missing&#39;) or scrape-lifecycle state (&#39;processing&#39;, &#39;failed&#39;). Omit for all. Does not affect the header stats. | [optional] 
 **schedule** | [**AmICitedPromptSchedule**](.md)| Restrict the returned rows to one scan cadence (e.g. &#39;daily&#39;). Omit for all cadences. | [optional] 
 **collector** | **str**| Only prompts AmICited Desktop checks (&#39;desktop&#39;) or the cloud checks (&#39;cloud&#39;). Omit for both. On prompts-metrics it narrows the rows, not the header stats. | [optional] 
 **article** | **str**| Restrict the returned rows to the prompts that have already produced an article (&#39;with&#39;) or have not produced one yet (&#39;without&#39;). Omit for both. Does not affect the header stats. | [optional] 
 **intent** | **str**| Restrict the returned rows to the prompts whose search intent is this one. A prompt nothing has labelled yet is excluded by any intent. Omit for every prompt. Does not affect the header stats. | [optional] 
 **prompt_id** | [**List[str]**](str.md)| Restrict the returned rows to these prompts (repeat the parameter for several). Omit for every prompt. Does not affect the header stats. | [optional] 

### Return type

[**AmICitedPromptsMetricsResponse**](AmICitedPromptsMetricsResponse.md)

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

# **get_setup_status**
> AmICitedSetupStatusResponse get_setup_status(workspace_id, domain_id=domain_id)

Get Setup Status

First-run "account setup" state for the workspace's AmICited section.

A cheap poll (one ES existence check + at most two PG counts) the frontend
gate uses to show a setup animation for a first-time user until their very
first AI response lands, then unlock the AmICited dashboard.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_setup_status_response import AmICitedSetupStatusResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain to report on; omit before a domain exists (optional)

    try:
        # Get Setup Status
        api_response = api_instance.get_setup_status(workspace_id, domain_id=domain_id)
        print("The response of AmICitedAnalyticsApi->get_setup_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_setup_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain to report on; omit before a domain exists | [optional] 

### Return type

[**AmICitedSetupStatusResponse**](AmICitedSetupStatusResponse.md)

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

# **get_shopping_metrics**
> AmICitedShoppingMetricsResponse get_shopping_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, placement=placement)

Get Shopping Metrics

The Shopping report: the product cards ChatGPT and Google showed for the
domain's tracked prompts, as headline counts against the previous window,
cards per day by channel, and the most shown products and sellers.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_shopping_metrics_response import AmICitedShoppingMetricsResponse
from flowhunt.models.shopping_placement import ShoppingPlacement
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to report on
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)
    placement = flowhunt.ShoppingPlacement() # ShoppingPlacement | 'free' for ChatGPT's product cards and Google's free listings, 'ads' for Google Shopping ads. Omit for both. (optional)

    try:
        # Get Shopping Metrics
        api_response = api_instance.get_shopping_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, placement=placement)
        print("The response of AmICitedAnalyticsApi->get_shopping_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_shopping_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to report on | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 
 **placement** | [**ShoppingPlacement**](.md)| &#39;free&#39; for ChatGPT&#39;s product cards and Google&#39;s free listings, &#39;ads&#39; for Google Shopping ads. Omit for both. | [optional] 

### Return type

[**AmICitedShoppingMetricsResponse**](AmICitedShoppingMetricsResponse.md)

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

# **get_source_detail**
> AmICitedSourceDetailResponse get_source_detail(workspace_id, domain_id, host, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id)

Get Source Detail

Drill-down for one cited host (the Sources drawer): its top cited pages
and the individual AI responses that cited it, each resolved back to the
prompt it answered.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_source_detail_response import AmICitedSourceDetailResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain the host was cited for
    host = 'host_example' # str | Cited host
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)

    try:
        # Get Source Detail
        api_response = api_instance.get_source_detail(workspace_id, domain_id, host, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id)
        print("The response of AmICitedAnalyticsApi->get_source_detail:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_source_detail: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain the host was cited for | 
 **host** | **str**| Cited host | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 

### Return type

[**AmICitedSourceDetailResponse**](AmICitedSourceDetailResponse.md)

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

# **get_source_groups**
> AmICitedSourceGroupsResponse get_source_groups(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, segment=segment, url_query=url_query, group_by=group_by, limit=limit, offset=offset)

Get Source Groups

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_source_groups_response import AmICitedSourceGroupsResponse
from flowhunt.models.citation_segment import CitationSegment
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to summarise
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict the rows to a single tracking country. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)
    segment = flowhunt.CitationSegment() # CitationSegment | Narrow to one slice of the cited sources. (optional)
    url_query = 'url_query_example' # str | Keep only cited URLs containing this text (case-insensitive). (optional)
    group_by = domain # str |  (optional) (default to domain)
    limit = 25 # int | How many groups to return. (optional) (default to 25)
    offset = 0 # int | Row offset the page starts at. (optional) (default to 0)

    try:
        # Get Source Groups
        api_response = api_instance.get_source_groups(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, segment=segment, url_query=url_query, group_by=group_by, limit=limit, offset=offset)
        print("The response of AmICitedAnalyticsApi->get_source_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_source_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to summarise | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict the rows to a single tracking country. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 
 **segment** | [**CitationSegment**](.md)| Narrow to one slice of the cited sources. | [optional] 
 **url_query** | **str**| Keep only cited URLs containing this text (case-insensitive). | [optional] 
 **group_by** | **str**|  | [optional] [default to domain]
 **limit** | **int**| How many groups to return. | [optional] [default to 25]
 **offset** | **int**| Row offset the page starts at. | [optional] [default to 0]

### Return type

[**AmICitedSourceGroupsResponse**](AmICitedSourceGroupsResponse.md)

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

# **get_source_urls**
> AmICitedSourceUrlsResponse get_source_urls(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, segment=segment, url_query=url_query, page_type=page_type, content_format=content_format, content_angle=content_angle, limit=limit, offset=offset)

Get Source Urls

One page of the Sources page's cited-URL table, most cited first.

Takes the Sources filters, plus the three page labels, which narrow in the
read so ``total`` counts every URL the table can reach. A page with no
stored label on a narrowed axis is left out.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_source_urls_response import AmICitedSourceUrlsResponse
from flowhunt.models.citation_segment import CitationSegment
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to summarise
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict the rows to a single tracking country. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)
    segment = flowhunt.CitationSegment() # CitationSegment | Narrow to one slice of the cited sources. (optional)
    url_query = 'url_query_example' # str | Keep only cited URLs containing this text (case-insensitive). (optional)
    page_type = 'page_type_example' # str | Keep only pages with this page type. (optional)
    content_format = 'content_format_example' # str | Keep only pages with this content format. (optional)
    content_angle = 'content_angle_example' # str | Keep only pages with this content angle. (optional)
    limit = 50 # int | How many URL rows to return. (optional) (default to 50)
    offset = 0 # int | Row offset the page starts at. (optional) (default to 0)

    try:
        # Get Source Urls
        api_response = api_instance.get_source_urls(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, segment=segment, url_query=url_query, page_type=page_type, content_format=content_format, content_angle=content_angle, limit=limit, offset=offset)
        print("The response of AmICitedAnalyticsApi->get_source_urls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_source_urls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to summarise | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict the rows to a single tracking country. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 
 **segment** | [**CitationSegment**](.md)| Narrow to one slice of the cited sources. | [optional] 
 **url_query** | **str**| Keep only cited URLs containing this text (case-insensitive). | [optional] 
 **page_type** | **str**| Keep only pages with this page type. | [optional] 
 **content_format** | **str**| Keep only pages with this content format. | [optional] 
 **content_angle** | **str**| Keep only pages with this content angle. | [optional] 
 **limit** | **int**| How many URL rows to return. | [optional] [default to 50]
 **offset** | **int**| Row offset the page starts at. | [optional] [default to 0]

### Return type

[**AmICitedSourceUrlsResponse**](AmICitedSourceUrlsResponse.md)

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

# **get_sources_metrics**
> AmICitedSourcesMetricsResponse get_sources_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, segment=segment, url_query=url_query)

Get Sources Metrics

Full metric payload for the Sources page — header counters, citations
over time (by provider and by top domain), the source × provider citation
matrix (domain + URL), and the ranked domain / URL tables. All computed
from real ``amicited_sources`` data.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_sources_metrics_response import AmICitedSourcesMetricsResponse
from flowhunt.models.citation_segment import CitationSegment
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to summarise
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Any of 1–32 comma-separated provider slugs. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Any of 1–100 comma-separated tag UUIDs. (optional)
    segment = flowhunt.CitationSegment() # CitationSegment | Narrow every figure to one slice of the cited sources: 'offsite' (every host but the tracked domain), a platform ('youtube', 'linkedin', 'reddit', 'facebook', 'medium', 'wikipedia', 'x'), or a source type ('ugc' for every platform, 'edu', 'org', 'other'). Omit for all sources. (optional)
    url_query = 'url_query_example' # str | Narrow every figure to cited URLs containing this text (case-insensitive). (optional)

    try:
        # Get Sources Metrics
        api_response = api_instance.get_sources_metrics(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, segment=segment, url_query=url_query)
        print("The response of AmICitedAnalyticsApi->get_sources_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->get_sources_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to summarise | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Any of 1–32 comma-separated provider slugs. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Any of 1–100 comma-separated tag UUIDs. | [optional] 
 **segment** | [**CitationSegment**](.md)| Narrow every figure to one slice of the cited sources: &#39;offsite&#39; (every host but the tracked domain), a platform (&#39;youtube&#39;, &#39;linkedin&#39;, &#39;reddit&#39;, &#39;facebook&#39;, &#39;medium&#39;, &#39;wikipedia&#39;, &#39;x&#39;), or a source type (&#39;ugc&#39; for every platform, &#39;edu&#39;, &#39;org&#39;, &#39;other&#39;). Omit for all sources. | [optional] 
 **url_query** | **str**| Narrow every figure to cited URLs containing this text (case-insensitive). | [optional] 

### Return type

[**AmICitedSourcesMetricsResponse**](AmICitedSourcesMetricsResponse.md)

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

# **list_prompt_citation_reports**
> CitationReportListResponse list_prompt_citation_reports(workspace_id, domain_id, prompt_id)

List Prompt Citation Reports

List previously generated Compare-any-URL reports for a prompt (#6431).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.citation_report_list_response import CitationReportListResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain
    prompt_id = 'prompt_id_example' # str | Prompt the reports belong to

    try:
        # List Prompt Citation Reports
        api_response = api_instance.list_prompt_citation_reports(workspace_id, domain_id, prompt_id)
        print("The response of AmICitedAnalyticsApi->list_prompt_citation_reports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->list_prompt_citation_reports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain | 
 **prompt_id** | **str**| Prompt the reports belong to | 

### Return type

[**CitationReportListResponse**](CitationReportListResponse.md)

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

# **regenerate_domain_semantic_map**
> SemanticMapRegenerateResponse regenerate_domain_semantic_map(workspace_id, domain_id)

Regenerate Domain Semantic Map

Force a domain-wide semantic-map rebuild (bypasses the daily throttle).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.semantic_map_regenerate_response import SemanticMapRegenerateResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to map

    try:
        # Regenerate Domain Semantic Map
        api_response = api_instance.regenerate_domain_semantic_map(workspace_id, domain_id)
        print("The response of AmICitedAnalyticsApi->regenerate_domain_semantic_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->regenerate_domain_semantic_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to map | 

### Return type

[**SemanticMapRegenerateResponse**](SemanticMapRegenerateResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **regenerate_prompt_semantic_map**
> SemanticMapRegenerateResponse regenerate_prompt_semantic_map(semantic_map_regenerate_request)

Regenerate Prompt Semantic Map

Enqueue semantic scatter-map regeneration for one prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.semantic_map_regenerate_request import SemanticMapRegenerateRequest
from flowhunt.models.semantic_map_regenerate_response import SemanticMapRegenerateResponse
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
    api_instance = flowhunt.AmICitedAnalyticsApi(api_client)
    semantic_map_regenerate_request = flowhunt.SemanticMapRegenerateRequest() # SemanticMapRegenerateRequest | 

    try:
        # Regenerate Prompt Semantic Map
        api_response = api_instance.regenerate_prompt_semantic_map(semantic_map_regenerate_request)
        print("The response of AmICitedAnalyticsApi->regenerate_prompt_semantic_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnalyticsApi->regenerate_prompt_semantic_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **semantic_map_regenerate_request** | [**SemanticMapRegenerateRequest**](SemanticMapRegenerateRequest.md)|  | 

### Return type

[**SemanticMapRegenerateResponse**](SemanticMapRegenerateResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

