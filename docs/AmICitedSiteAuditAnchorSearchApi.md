# flowhunt.AmICitedSiteAuditAnchorSearchApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_anchor_search_analysis**](AmICitedSiteAuditAnchorSearchApi.md#get_anchor_search_analysis) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses/{analysis_id} | Get Anchor Search Analysis
[**get_site_audit_anchor_search_report**](AmICitedSiteAuditAnchorSearchApi.md#get_site_audit_anchor_search_report) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-report | Get Site Audit Anchor Search Report
[**start_anchor_search_analysis**](AmICitedSiteAuditAnchorSearchApi.md#start_anchor_search_analysis) | **POST** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses | Start Anchor Search Analysis


# **get_anchor_search_analysis**
> AnchorSearchAnalysisResponse get_anchor_search_analysis(domain_id, analysis_id, workspace_id, scope=scope, match_mode=match_mode, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

Get Anchor Search Analysis

Poll or page one tenant-bound analysis without rescanning source marts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.anchor_search_analysis_response import AnchorSearchAnalysisResponse
from flowhunt.models.anchor_search_match_mode import AnchorSearchMatchMode
from flowhunt.models.anchor_search_scope import AnchorSearchScope
from flowhunt.models.anchor_search_sort import AnchorSearchSort
from flowhunt.models.app_domain_amicited_anchor_search_models_sort_order import AppDomainAmicitedAnchorSearchModelsSortOrder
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
    api_instance = flowhunt.AmICitedSiteAuditAnchorSearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    analysis_id = 'analysis_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    scope = flowhunt.AnchorSearchScope() # AnchorSearchScope |  (optional)
    match_mode = flowhunt.AnchorSearchMatchMode() # AnchorSearchMatchMode |  (optional)
    sort = flowhunt.AnchorSearchSort() # AnchorSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedAnchorSearchModelsSortOrder() # AppDomainAmicitedAnchorSearchModelsSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 25 # int |  (optional) (default to 25)

    try:
        # Get Anchor Search Analysis
        api_response = api_instance.get_anchor_search_analysis(domain_id, analysis_id, workspace_id, scope=scope, match_mode=match_mode, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedSiteAuditAnchorSearchApi->get_anchor_search_analysis:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditAnchorSearchApi->get_anchor_search_analysis: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **analysis_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **scope** | [**AnchorSearchScope**](.md)|  | [optional] 
 **match_mode** | [**AnchorSearchMatchMode**](.md)|  | [optional] 
 **sort** | [**AnchorSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedAnchorSearchModelsSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 25]

### Return type

[**AnchorSearchAnalysisResponse**](AnchorSearchAnalysisResponse.md)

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

# **get_site_audit_anchor_search_report**
> AnchorSearchAnalysisResponse get_site_audit_anchor_search_report(domain_id, workspace_id, scope=scope, match_mode=match_mode, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

Get Site Audit Anchor Search Report

Read the automatic report or coalesce one stable legacy backfill.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.anchor_search_analysis_response import AnchorSearchAnalysisResponse
from flowhunt.models.anchor_search_match_mode import AnchorSearchMatchMode
from flowhunt.models.anchor_search_scope import AnchorSearchScope
from flowhunt.models.anchor_search_sort import AnchorSearchSort
from flowhunt.models.app_domain_amicited_anchor_search_models_sort_order import AppDomainAmicitedAnchorSearchModelsSortOrder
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
    api_instance = flowhunt.AmICitedSiteAuditAnchorSearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    scope = flowhunt.AnchorSearchScope() # AnchorSearchScope |  (optional)
    match_mode = flowhunt.AnchorSearchMatchMode() # AnchorSearchMatchMode |  (optional)
    sort = flowhunt.AnchorSearchSort() # AnchorSearchSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedAnchorSearchModelsSortOrder() # AppDomainAmicitedAnchorSearchModelsSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 25 # int |  (optional) (default to 25)

    try:
        # Get Site Audit Anchor Search Report
        api_response = api_instance.get_site_audit_anchor_search_report(domain_id, workspace_id, scope=scope, match_mode=match_mode, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedSiteAuditAnchorSearchApi->get_site_audit_anchor_search_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditAnchorSearchApi->get_site_audit_anchor_search_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **scope** | [**AnchorSearchScope**](.md)|  | [optional] 
 **match_mode** | [**AnchorSearchMatchMode**](.md)|  | [optional] 
 **sort** | [**AnchorSearchSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedAnchorSearchModelsSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 25]

### Return type

[**AnchorSearchAnalysisResponse**](AnchorSearchAnalysisResponse.md)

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

# **start_anchor_search_analysis**
> AnchorSearchAnalysisResponse start_anchor_search_analysis(domain_id, anchor_search_analysis_request)

Start Anchor Search Analysis

Build both scopes and matching modes from one immutable graph snapshot.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.anchor_search_analysis_request import AnchorSearchAnalysisRequest
from flowhunt.models.anchor_search_analysis_response import AnchorSearchAnalysisResponse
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
    api_instance = flowhunt.AmICitedSiteAuditAnchorSearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    anchor_search_analysis_request = flowhunt.AnchorSearchAnalysisRequest() # AnchorSearchAnalysisRequest | 

    try:
        # Start Anchor Search Analysis
        api_response = api_instance.start_anchor_search_analysis(domain_id, anchor_search_analysis_request)
        print("The response of AmICitedSiteAuditAnchorSearchApi->start_anchor_search_analysis:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditAnchorSearchApi->start_anchor_search_analysis: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **anchor_search_analysis_request** | [**AnchorSearchAnalysisRequest**](AnchorSearchAnalysisRequest.md)|  | 

### Return type

[**AnchorSearchAnalysisResponse**](AnchorSearchAnalysisResponse.md)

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

