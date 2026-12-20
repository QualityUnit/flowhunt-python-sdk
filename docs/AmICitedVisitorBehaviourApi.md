# flowhunt.AmICitedVisitorBehaviourApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_clarity_overview**](AmICitedVisitorBehaviourApi.md#get_clarity_overview) | **GET** /v2/amicited/ux-analytics/overview | Get Clarity Overview
[**get_clarity_page_trend**](AmICitedVisitorBehaviourApi.md#get_clarity_page_trend) | **GET** /v2/amicited/ux-analytics/page-trend | Get Clarity Page Trend
[**get_clarity_pages**](AmICitedVisitorBehaviourApi.md#get_clarity_pages) | **GET** /v2/amicited/ux-analytics/pages | Get Clarity Pages


# **get_clarity_overview**
> AmICitedClarityOverviewResponse get_clarity_overview(start_date, end_date, workspace_id, domain_id, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)

Get Clarity Overview

Return site behaviour against the previous period, by channel and AI source.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_clarity_overview_response import AmICitedClarityOverviewResponse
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
    api_instance = flowhunt.AmICitedVisitorBehaviourApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    comparison_start_date = '2013-10-20' # date | First day of the comparison window (optional)
    comparison_end_date = '2013-10-20' # date | Last day of the comparison window, inclusive (optional)

    try:
        # Get Clarity Overview
        api_response = api_instance.get_clarity_overview(start_date, end_date, workspace_id, domain_id, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)
        print("The response of AmICitedVisitorBehaviourApi->get_clarity_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedVisitorBehaviourApi->get_clarity_overview: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **comparison_start_date** | **date**| First day of the comparison window | [optional] 
 **comparison_end_date** | **date**| Last day of the comparison window, inclusive | [optional] 

### Return type

[**AmICitedClarityOverviewResponse**](AmICitedClarityOverviewResponse.md)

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

# **get_clarity_page_trend**
> AmICitedClarityPageTrendResponse get_clarity_page_trend(start_date, end_date, workspace_id, domain_id, url, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)

Get Clarity Page Trend

Return one page's daily sessions, AI sessions, friction and reading.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_clarity_page_trend_response import AmICitedClarityPageTrendResponse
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
    api_instance = flowhunt.AmICitedVisitorBehaviourApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    url = 'url_example' # str | A page URL exactly as the page list returns it
    comparison_start_date = '2013-10-20' # date | First day of the comparison window (optional)
    comparison_end_date = '2013-10-20' # date | Last day of the comparison window, inclusive (optional)

    try:
        # Get Clarity Page Trend
        api_response = api_instance.get_clarity_page_trend(start_date, end_date, workspace_id, domain_id, url, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)
        print("The response of AmICitedVisitorBehaviourApi->get_clarity_page_trend:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedVisitorBehaviourApi->get_clarity_page_trend: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **url** | **str**| A page URL exactly as the page list returns it | 
 **comparison_start_date** | **date**| First day of the comparison window | [optional] 
 **comparison_end_date** | **date**| Last day of the comparison window, inclusive | [optional] 

### Return type

[**AmICitedClarityPageTrendResponse**](AmICitedClarityPageTrendResponse.md)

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

# **get_clarity_pages**
> AmICitedClarityPagesResponse get_clarity_pages(start_date, end_date, workspace_id, domain_id, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, sort=sort, issue=issue, search=search, limit=limit, offset=offset)

Get Clarity Pages

Return pages ranked by the visitors their problems cost, with issues.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_clarity_pages_response import AmICitedClarityPagesResponse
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
    api_instance = flowhunt.AmICitedVisitorBehaviourApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    comparison_start_date = '2013-10-20' # date | First day of the comparison window (optional)
    comparison_end_date = '2013-10-20' # date | Last day of the comparison window, inclusive (optional)
    sort = priority # str | priority ranks by visitors who hit a frustration signal, counting search and AI visitors twice; scroll_depth puts the least-read pages first; the others order largest first (optional) (default to priority)
    issue = 'issue_example' # str | Only pages flagged with this issue (optional)
    search = 'search_example' # str | Only URLs containing this text (optional)
    limit = 50 # int | Pages per page (optional) (default to 50)
    offset = 0 # int | Pages to skip (optional) (default to 0)

    try:
        # Get Clarity Pages
        api_response = api_instance.get_clarity_pages(start_date, end_date, workspace_id, domain_id, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, sort=sort, issue=issue, search=search, limit=limit, offset=offset)
        print("The response of AmICitedVisitorBehaviourApi->get_clarity_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedVisitorBehaviourApi->get_clarity_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **comparison_start_date** | **date**| First day of the comparison window | [optional] 
 **comparison_end_date** | **date**| Last day of the comparison window, inclusive | [optional] 
 **sort** | **str**| priority ranks by visitors who hit a frustration signal, counting search and AI visitors twice; scroll_depth puts the least-read pages first; the others order largest first | [optional] [default to priority]
 **issue** | **str**| Only pages flagged with this issue | [optional] 
 **search** | **str**| Only URLs containing this text | [optional] 
 **limit** | **int**| Pages per page | [optional] [default to 50]
 **offset** | **int**| Pages to skip | [optional] [default to 0]

### Return type

[**AmICitedClarityPagesResponse**](AmICitedClarityPagesResponse.md)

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

