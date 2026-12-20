# flowhunt.AmICitedSiteAuditApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_site_audit**](AmICitedSiteAuditApi.md#confirm_site_audit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs | Confirm Site Audit
[**create_lighthouse_report**](AmICitedSiteAuditApi.md#create_lighthouse_report) | **POST** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | Create Lighthouse Report
[**create_site_audit_sitemap_discovery**](AmICitedSiteAuditApi.md#create_site_audit_sitemap_discovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries | Create Site Audit Sitemap Discovery
[**export_site_audit_rule_links**](AmICitedSiteAuditApi.md#export_site_audit_rule_links) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links/export | Export Site Audit Rule Links
[**export_site_audit_signal_pages**](AmICitedSiteAuditApi.md#export_site_audit_signal_pages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages/export | Export Site Audit Signal Pages
[**get_lighthouse_report**](AmICitedSiteAuditApi.md#get_lighthouse_report) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports/{report_id} | Get Lighthouse Report
[**get_site_audit_anchor_alignment**](AmICitedSiteAuditApi.md#get_site_audit_anchor_alignment) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-alignment | Get Site Audit Anchor Alignment
[**get_site_audit_anchor_texts**](AmICitedSiteAuditApi.md#get_site_audit_anchor_texts) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-texts | Get Site Audit Anchor Texts
[**get_site_audit_internal_links**](AmICitedSiteAuditApi.md#get_site_audit_internal_links) | **GET** /v2/amicited/domains/{domain_id}/site-audit/internal-links | Get Site Audit Internal Links
[**get_site_audit_live_results**](AmICitedSiteAuditApi.md#get_site_audit_live_results) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/live | Get Site Audit Live Results
[**get_site_audit_overview**](AmICitedSiteAuditApi.md#get_site_audit_overview) | **GET** /v2/amicited/domains/{domain_id}/site-audit/overview | Get Site Audit Overview
[**get_site_audit_response_times**](AmICitedSiteAuditApi.md#get_site_audit_response_times) | **GET** /v2/amicited/domains/{domain_id}/site-audit/response-times | Get Site Audit Response Times
[**get_site_audit_rule_link_drift**](AmICitedSiteAuditApi.md#get_site_audit_rule_link_drift) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-link-drift | Get Site Audit Rule Link Drift
[**get_site_audit_run**](AmICitedSiteAuditApi.md#get_site_audit_run) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id} | Get Site Audit Run
[**get_site_audit_signal_correlations**](AmICitedSiteAuditApi.md#get_site_audit_signal_correlations) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-correlations | Get Site Audit Signal Correlations
[**get_site_audit_signal_pages**](AmICitedSiteAuditApi.md#get_site_audit_signal_pages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages | Get Site Audit Signal Pages
[**get_site_audit_sitemap_discovery**](AmICitedSiteAuditApi.md#get_site_audit_sitemap_discovery) | **GET** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id} | Get Site Audit Sitemap Discovery
[**get_site_audit_vocabulary**](AmICitedSiteAuditApi.md#get_site_audit_vocabulary) | **GET** /v2/amicited/domains/{domain_id}/site-audit/vocabulary | Get Site Audit Vocabulary
[**list_lighthouse_reports**](AmICitedSiteAuditApi.md#list_lighthouse_reports) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | List Lighthouse Reports
[**list_site_audit_issues**](AmICitedSiteAuditApi.md#list_site_audit_issues) | **GET** /v2/amicited/domains/{domain_id}/site-audit/issues | List Site Audit Issues
[**list_site_audit_outbound_domains**](AmICitedSiteAuditApi.md#list_site_audit_outbound_domains) | **GET** /v2/amicited/domains/{domain_id}/site-audit/outbound-domains | List Site Audit Outbound Domains
[**list_site_audit_page_links**](AmICitedSiteAuditApi.md#list_site_audit_page_links) | **GET** /v2/amicited/domains/{domain_id}/site-audit/links | List Site Audit Page Links
[**list_site_audit_pages**](AmICitedSiteAuditApi.md#list_site_audit_pages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/pages | List Site Audit Pages
[**list_site_audit_rule_links**](AmICitedSiteAuditApi.md#list_site_audit_rule_links) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links | List Site Audit Rule Links
[**list_site_audit_runs**](AmICitedSiteAuditApi.md#list_site_audit_runs) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs | List Site Audit Runs
[**quote_site_audit**](AmICitedSiteAuditApi.md#quote_site_audit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/quotes | Quote Site Audit
[**read_site_audit_sitemap_discovery**](AmICitedSiteAuditApi.md#read_site_audit_sitemap_discovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id}/read | Read Site Audit Sitemap Discovery
[**run_site_audit_now**](AmICitedSiteAuditApi.md#run_site_audit_now) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/run-now | Run Site Audit Now
[**stop_site_audit**](AmICitedSiteAuditApi.md#stop_site_audit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/stop | Stop Site Audit


# **confirm_site_audit**
> SiteAuditRunSchema confirm_site_audit(domain_id, workspace_id, site_audit_confirm_request)

Confirm Site Audit

Confirm a priced scan and place it in the schedule.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_confirm_request import SiteAuditConfirmRequest
from flowhunt.models.site_audit_run_schema import SiteAuditRunSchema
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    site_audit_confirm_request = flowhunt.SiteAuditConfirmRequest() # SiteAuditConfirmRequest | 

    try:
        # Confirm Site Audit
        api_response = api_instance.confirm_site_audit(domain_id, workspace_id, site_audit_confirm_request)
        print("The response of AmICitedSiteAuditApi->confirm_site_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->confirm_site_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **site_audit_confirm_request** | [**SiteAuditConfirmRequest**](SiteAuditConfirmRequest.md)|  | 

### Return type

[**SiteAuditRunSchema**](SiteAuditRunSchema.md)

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

# **create_lighthouse_report**
> LighthouseReportResponse create_lighthouse_report(domain_id, workspace_id, lighthouse_report_request)

Create Lighthouse Report

Enqueue a paid Lighthouse report for one URL or audit sample.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.lighthouse_report_request import LighthouseReportRequest
from flowhunt.models.lighthouse_report_response import LighthouseReportResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    lighthouse_report_request = flowhunt.LighthouseReportRequest() # LighthouseReportRequest | 

    try:
        # Create Lighthouse Report
        api_response = api_instance.create_lighthouse_report(domain_id, workspace_id, lighthouse_report_request)
        print("The response of AmICitedSiteAuditApi->create_lighthouse_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->create_lighthouse_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **lighthouse_report_request** | [**LighthouseReportRequest**](LighthouseReportRequest.md)|  | 

### Return type

[**LighthouseReportResponse**](LighthouseReportResponse.md)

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

# **create_site_audit_sitemap_discovery**
> SiteAuditSitemapDiscoveryResponse create_site_audit_sitemap_discovery(domain_id, workspace_id, request_body)

Create Site Audit Sitemap Discovery

Queue bounded sitemap discovery before selecting files to read.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_sitemap_discovery_response import SiteAuditSitemapDiscoveryResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    request_body = None # Dict[str, object] | 

    try:
        # Create Site Audit Sitemap Discovery
        api_response = api_instance.create_site_audit_sitemap_discovery(domain_id, workspace_id, request_body)
        print("The response of AmICitedSiteAuditApi->create_site_audit_sitemap_discovery:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->create_site_audit_sitemap_discovery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **request_body** | [**Dict[str, object]**](object.md)|  | 

### Return type

[**SiteAuditSitemapDiscoveryResponse**](SiteAuditSitemapDiscoveryResponse.md)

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

# **export_site_audit_rule_links**
> SiteAuditRuleLinksResponse export_site_audit_rule_links(domain_id, workspace_id, filter=filter, run_id=run_id, rule_id=rule_id, authored_only=authored_only, sort=sort, descending=descending, limit=limit, offset=offset)

Export Site Audit Rule Links

Return every edge the filter matches, unpaged, for the table's CSV export.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_rule_links_response import SiteAuditRuleLinksResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    run_id = 'run_id_example' # str |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    authored_only = True # bool |  (optional) (default to True)
    sort = 'links' # str |  (optional) (default to 'links')
    descending = True # bool |  (optional) (default to True)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Export Site Audit Rule Links
        api_response = api_instance.export_site_audit_rule_links(domain_id, workspace_id, filter=filter, run_id=run_id, rule_id=rule_id, authored_only=authored_only, sort=sort, descending=descending, limit=limit, offset=offset)
        print("The response of AmICitedSiteAuditApi->export_site_audit_rule_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->export_site_audit_rule_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **run_id** | **str**|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **authored_only** | **bool**|  | [optional] [default to True]
 **sort** | **str**|  | [optional] [default to &#39;links&#39;]
 **descending** | **bool**|  | [optional] [default to True]
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**SiteAuditRuleLinksResponse**](SiteAuditRuleLinksResponse.md)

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

# **export_site_audit_signal_pages**
> SiteAuditSignalPagesResponse export_site_audit_signal_pages(domain_id, signal, workspace_id, run_id=run_id, sort=sort, descending=descending)

Export Site Audit Signal Pages

Return a capped, unpaged URL list for signal CSV export.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_signal_pages_response import SiteAuditSignalPagesResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    signal = 'signal_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)
    sort = 'signal_value' # str |  (optional) (default to 'signal_value')
    descending = False # bool |  (optional) (default to False)

    try:
        # Export Site Audit Signal Pages
        api_response = api_instance.export_site_audit_signal_pages(domain_id, signal, workspace_id, run_id=run_id, sort=sort, descending=descending)
        print("The response of AmICitedSiteAuditApi->export_site_audit_signal_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->export_site_audit_signal_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **signal** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 
 **sort** | **str**|  | [optional] [default to &#39;signal_value&#39;]
 **descending** | **bool**|  | [optional] [default to False]

### Return type

[**SiteAuditSignalPagesResponse**](SiteAuditSignalPagesResponse.md)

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

# **get_lighthouse_report**
> LighthouseReportResponse get_lighthouse_report(domain_id, report_id, workspace_id, page_url=page_url)

Get Lighthouse Report

Read one tenant-scoped Lighthouse report or exact page result.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.lighthouse_report_response import LighthouseReportResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    report_id = 'report_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    page_url = 'page_url_example' # str |  (optional)

    try:
        # Get Lighthouse Report
        api_response = api_instance.get_lighthouse_report(domain_id, report_id, workspace_id, page_url=page_url)
        print("The response of AmICitedSiteAuditApi->get_lighthouse_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_lighthouse_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **report_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **page_url** | **str**|  | [optional] 

### Return type

[**LighthouseReportResponse**](LighthouseReportResponse.md)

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

# **get_site_audit_anchor_alignment**
> SiteAuditAnchorAlignmentResponse get_site_audit_anchor_alignment(domain_id, workspace_id, url)

Get Site Audit Anchor Alignment

Compare internal anchors with organic queries and paid search terms.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_anchor_alignment_response import SiteAuditAnchorAlignmentResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    url = 'url_example' # str | 

    try:
        # Get Site Audit Anchor Alignment
        api_response = api_instance.get_site_audit_anchor_alignment(domain_id, workspace_id, url)
        print("The response of AmICitedSiteAuditApi->get_site_audit_anchor_alignment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_anchor_alignment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **url** | **str**|  | 

### Return type

[**SiteAuditAnchorAlignmentResponse**](SiteAuditAnchorAlignmentResponse.md)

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

# **get_site_audit_anchor_texts**
> SiteAuditAnchorTextsResponse get_site_audit_anchor_texts(domain_id, workspace_id, run_id=run_id, link_type=link_type)

Get Site Audit Anchor Texts

Return what a domain's internal anchors say and what they break.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_anchor_texts_response import SiteAuditAnchorTextsResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)
    link_type = 'all' # str | Which links to count: all, editorial, furniture, or one placement (optional) (default to 'all')

    try:
        # Get Site Audit Anchor Texts
        api_response = api_instance.get_site_audit_anchor_texts(domain_id, workspace_id, run_id=run_id, link_type=link_type)
        print("The response of AmICitedSiteAuditApi->get_site_audit_anchor_texts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_anchor_texts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 
 **link_type** | **str**| Which links to count: all, editorial, furniture, or one placement | [optional] [default to &#39;all&#39;]

### Return type

[**SiteAuditAnchorTextsResponse**](SiteAuditAnchorTextsResponse.md)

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

# **get_site_audit_internal_links**
> SiteAuditInternalLinksResponse get_site_audit_internal_links(domain_id, workspace_id, start_date=start_date, end_date=end_date, run_id=run_id)

Get Site Audit Internal Links

Return how a finished scan's internal links are spread and what they earn.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_internal_links_response import SiteAuditInternalLinksResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    start_date = '2013-10-20' # date | Start of the traffic window (UTC); omit both start_date and end_date for a trailing 28-day window ending yesterday (optional)
    end_date = '2013-10-20' # date | End of the traffic window (UTC, inclusive) (optional)
    run_id = 'run_id_example' # str |  (optional)

    try:
        # Get Site Audit Internal Links
        api_response = api_instance.get_site_audit_internal_links(domain_id, workspace_id, start_date=start_date, end_date=end_date, run_id=run_id)
        print("The response of AmICitedSiteAuditApi->get_site_audit_internal_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_internal_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **start_date** | **date**| Start of the traffic window (UTC); omit both start_date and end_date for a trailing 28-day window ending yesterday | [optional] 
 **end_date** | **date**| End of the traffic window (UTC, inclusive) | [optional] 
 **run_id** | **str**|  | [optional] 

### Return type

[**SiteAuditInternalLinksResponse**](SiteAuditInternalLinksResponse.md)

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

# **get_site_audit_live_results**
> SiteAuditLiveResponse get_site_audit_live_results(domain_id, run_id, workspace_id, limit=limit, offset=offset, sort=sort, descending=descending, search=search)

Get Site Audit Live Results

Return durable extraction facts while one audit run is live.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_live_response import SiteAuditLiveResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    sort = 'sort_example' # str |  (optional)
    descending = True # bool |  (optional)
    search = 'search_example' # str |  (optional)

    try:
        # Get Site Audit Live Results
        api_response = api_instance.get_site_audit_live_results(domain_id, run_id, workspace_id, limit=limit, offset=offset, sort=sort, descending=descending, search=search)
        print("The response of AmICitedSiteAuditApi->get_site_audit_live_results:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_live_results: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **sort** | **str**|  | [optional] 
 **descending** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 

### Return type

[**SiteAuditLiveResponse**](SiteAuditLiveResponse.md)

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

# **get_site_audit_overview**
> SiteAuditOverviewResponse get_site_audit_overview(domain_id, workspace_id, run_id=run_id)

Get Site Audit Overview

Return technical, issue, and graph headlines for a finished scan.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_overview_response import SiteAuditOverviewResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)

    try:
        # Get Site Audit Overview
        api_response = api_instance.get_site_audit_overview(domain_id, workspace_id, run_id=run_id)
        print("The response of AmICitedSiteAuditApi->get_site_audit_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_overview: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 

### Return type

[**SiteAuditOverviewResponse**](SiteAuditOverviewResponse.md)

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

# **get_site_audit_response_times**
> SiteAuditResponseTimesResponse get_site_audit_response_times(domain_id, workspace_id, run_id=run_id)

Get Site Audit Response Times

Return response-time percentiles and failures for a finished scan.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_response_times_response import SiteAuditResponseTimesResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)

    try:
        # Get Site Audit Response Times
        api_response = api_instance.get_site_audit_response_times(domain_id, workspace_id, run_id=run_id)
        print("The response of AmICitedSiteAuditApi->get_site_audit_response_times:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_response_times: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 

### Return type

[**SiteAuditResponseTimesResponse**](SiteAuditResponseTimesResponse.md)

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

# **get_site_audit_rule_link_drift**
> SiteAuditRuleLinkDriftResponse get_site_audit_rule_link_drift(domain_id, workspace_id, filter=filter, run_id=run_id, rule_id=rule_id, authored_only=authored_only)

Get Site Audit Rule Link Drift

Return drift averages, bands and the traffic heat map behind the charts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_rule_link_drift_response import SiteAuditRuleLinkDriftResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    run_id = 'run_id_example' # str |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    authored_only = True # bool |  (optional) (default to True)

    try:
        # Get Site Audit Rule Link Drift
        api_response = api_instance.get_site_audit_rule_link_drift(domain_id, workspace_id, filter=filter, run_id=run_id, rule_id=rule_id, authored_only=authored_only)
        print("The response of AmICitedSiteAuditApi->get_site_audit_rule_link_drift:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_rule_link_drift: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **run_id** | **str**|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **authored_only** | **bool**|  | [optional] [default to True]

### Return type

[**SiteAuditRuleLinkDriftResponse**](SiteAuditRuleLinkDriftResponse.md)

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

# **get_site_audit_run**
> SiteAuditRunSchema get_site_audit_run(domain_id, run_id, workspace_id)

Get Site Audit Run

Return one scan and its current progress.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_run_schema import SiteAuditRunSchema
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Site Audit Run
        api_response = api_instance.get_site_audit_run(domain_id, run_id, workspace_id)
        print("The response of AmICitedSiteAuditApi->get_site_audit_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**SiteAuditRunSchema**](SiteAuditRunSchema.md)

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

# **get_site_audit_signal_correlations**
> SiteAuditSignalCorrelationsResponse get_site_audit_signal_correlations(domain_id, workspace_id, run_id=run_id)

Get Site Audit Signal Correlations

Compare audit page signals with recent organic search positions.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_signal_correlations_response import SiteAuditSignalCorrelationsResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)

    try:
        # Get Site Audit Signal Correlations
        api_response = api_instance.get_site_audit_signal_correlations(domain_id, workspace_id, run_id=run_id)
        print("The response of AmICitedSiteAuditApi->get_site_audit_signal_correlations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_signal_correlations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 

### Return type

[**SiteAuditSignalCorrelationsResponse**](SiteAuditSignalCorrelationsResponse.md)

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

# **get_site_audit_signal_pages**
> SiteAuditSignalPagesResponse get_site_audit_signal_pages(domain_id, signal, workspace_id, run_id=run_id, limit=limit, offset=offset, sort=sort, descending=descending)

Get Site Audit Signal Pages

List audited URLs and their value for one signal.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_signal_pages_response import SiteAuditSignalPagesResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    signal = 'signal_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    sort = 'signal_value' # str |  (optional) (default to 'signal_value')
    descending = False # bool |  (optional) (default to False)

    try:
        # Get Site Audit Signal Pages
        api_response = api_instance.get_site_audit_signal_pages(domain_id, signal, workspace_id, run_id=run_id, limit=limit, offset=offset, sort=sort, descending=descending)
        print("The response of AmICitedSiteAuditApi->get_site_audit_signal_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_signal_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **signal** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **sort** | **str**|  | [optional] [default to &#39;signal_value&#39;]
 **descending** | **bool**|  | [optional] [default to False]

### Return type

[**SiteAuditSignalPagesResponse**](SiteAuditSignalPagesResponse.md)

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

# **get_site_audit_sitemap_discovery**
> SiteAuditSitemapDiscoveryResponse get_site_audit_sitemap_discovery(domain_id, discovery_id, workspace_id)

Get Site Audit Sitemap Discovery

Poll inventory, selected-file progress, expiry and recoverable errors.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_sitemap_discovery_response import SiteAuditSitemapDiscoveryResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    discovery_id = 'discovery_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Site Audit Sitemap Discovery
        api_response = api_instance.get_site_audit_sitemap_discovery(domain_id, discovery_id, workspace_id)
        print("The response of AmICitedSiteAuditApi->get_site_audit_sitemap_discovery:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_sitemap_discovery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **discovery_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**SiteAuditSitemapDiscoveryResponse**](SiteAuditSitemapDiscoveryResponse.md)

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

# **get_site_audit_vocabulary**
> SiteAuditVocabularyResponse get_site_audit_vocabulary(domain_id, workspace_id, run_id=run_id, link_type=link_type, source=source)

Get Site Audit Vocabulary

Return the words a domain links with beside the words it is found by.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_vocabulary_response import SiteAuditVocabularyResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)
    link_type = 'all' # str | Which links to count: all, editorial, furniture, or one placement (optional) (default to 'all')
    source = 'organic' # str | Which vocabulary to compare against: organic search terms, the paid keywords bid on, or the paid search terms people typed (optional) (default to 'organic')

    try:
        # Get Site Audit Vocabulary
        api_response = api_instance.get_site_audit_vocabulary(domain_id, workspace_id, run_id=run_id, link_type=link_type, source=source)
        print("The response of AmICitedSiteAuditApi->get_site_audit_vocabulary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->get_site_audit_vocabulary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 
 **link_type** | **str**| Which links to count: all, editorial, furniture, or one placement | [optional] [default to &#39;all&#39;]
 **source** | **str**| Which vocabulary to compare against: organic search terms, the paid keywords bid on, or the paid search terms people typed | [optional] [default to &#39;organic&#39;]

### Return type

[**SiteAuditVocabularyResponse**](SiteAuditVocabularyResponse.md)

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

# **list_lighthouse_reports**
> LighthouseReportHistoryResponse list_lighthouse_reports(domain_id, workspace_id, cursor=cursor, limit=limit)

List Lighthouse Reports

List durable Lighthouse executions newest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.lighthouse_report_history_response import LighthouseReportHistoryResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    cursor = 'cursor_example' # str |  (optional)
    limit = 20 # int |  (optional) (default to 20)

    try:
        # List Lighthouse Reports
        api_response = api_instance.list_lighthouse_reports(domain_id, workspace_id, cursor=cursor, limit=limit)
        print("The response of AmICitedSiteAuditApi->list_lighthouse_reports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_lighthouse_reports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **cursor** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 20]

### Return type

[**LighthouseReportHistoryResponse**](LighthouseReportHistoryResponse.md)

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

# **list_site_audit_issues**
> SiteAuditIssuesResponse list_site_audit_issues(domain_id, workspace_id, code, run_id=run_id, limit=limit, offset=offset, sort=sort, descending=descending, search=search)

List Site Audit Issues

List pages that trip one issue code.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_issues_response import SiteAuditIssuesResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    code = 'code_example' # str | Issue code from the site-audit overview
    run_id = 'run_id_example' # str |  (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    sort = 'sort_example' # str |  (optional)
    descending = True # bool |  (optional)
    search = 'search_example' # str |  (optional)

    try:
        # List Site Audit Issues
        api_response = api_instance.list_site_audit_issues(domain_id, workspace_id, code, run_id=run_id, limit=limit, offset=offset, sort=sort, descending=descending, search=search)
        print("The response of AmICitedSiteAuditApi->list_site_audit_issues:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_site_audit_issues: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **code** | **str**| Issue code from the site-audit overview | 
 **run_id** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **sort** | **str**|  | [optional] 
 **descending** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 

### Return type

[**SiteAuditIssuesResponse**](SiteAuditIssuesResponse.md)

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

# **list_site_audit_outbound_domains**
> SiteAuditOutboundDomainsResponse list_site_audit_outbound_domains(domain_id, workspace_id, limit=limit, offset=offset, sort=sort, descending=descending, search=search)

List Site Audit Outbound Domains

List the foreign domains receiving the domain's outbound links.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_outbound_domains_response import SiteAuditOutboundDomainsResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    sort = 'sort_example' # str |  (optional)
    descending = True # bool |  (optional)
    search = 'search_example' # str |  (optional)

    try:
        # List Site Audit Outbound Domains
        api_response = api_instance.list_site_audit_outbound_domains(domain_id, workspace_id, limit=limit, offset=offset, sort=sort, descending=descending, search=search)
        print("The response of AmICitedSiteAuditApi->list_site_audit_outbound_domains:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_site_audit_outbound_domains: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **sort** | **str**|  | [optional] 
 **descending** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 

### Return type

[**SiteAuditOutboundDomainsResponse**](SiteAuditOutboundDomainsResponse.md)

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

# **list_site_audit_page_links**
> SiteAuditLinksResponse list_site_audit_page_links(domain_id, workspace_id, url, direction=direction, include_removed=include_removed, limit=limit, offset=offset)

List Site Audit Page Links

List current or historical inbound or outbound page links.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_links_response import SiteAuditLinksResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    url = 'url_example' # str | 
    direction = 'inbound' # str |  (optional) (default to 'inbound')
    include_removed = False # bool |  (optional) (default to False)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Site Audit Page Links
        api_response = api_instance.list_site_audit_page_links(domain_id, workspace_id, url, direction=direction, include_removed=include_removed, limit=limit, offset=offset)
        print("The response of AmICitedSiteAuditApi->list_site_audit_page_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_site_audit_page_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **url** | **str**|  | 
 **direction** | **str**|  | [optional] [default to &#39;inbound&#39;]
 **include_removed** | **bool**|  | [optional] [default to False]
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**SiteAuditLinksResponse**](SiteAuditLinksResponse.md)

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

# **list_site_audit_pages**
> SiteAuditPagesResponse list_site_audit_pages(domain_id, workspace_id, run_id=run_id, sort=sort, descending=descending, search=search, page_type=page_type, content_format=content_format, content_angle=content_angle, filter=filter, limit=limit, offset=offset)

List Site Audit Pages

List one scan's pages alongside internal-link and traffic metrics.

`filter` stacks conditions on the page itself: `inbound_internal:lte:0`
for orphans, `in_sitemap:is:yes`, `click_depth:gte:4`,
`organic_clicks:lte:0`, `page:contains:/blog/`, and the paid and
impression equivalents. The same list the link-rule import wizard's page
step sends, so what a reader sees while choosing pages is what the
import narrows by.

`page_type`, `content_format` and `content_angle` narrow on the three
page labels instead, each independently. A page with no stored label on a
narrowed axis is left out rather than kept, because the filter asks for
pages that *are* that kind.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_pages_response import SiteAuditPagesResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    run_id = 'run_id_example' # str |  (optional)
    sort = pagerank # str |  (optional) (default to pagerank)
    descending = True # bool |  (optional) (default to True)
    search = 'search_example' # str |  (optional)
    page_type = 'page_type_example' # str |  (optional)
    content_format = 'content_format_example' # str |  (optional)
    content_angle = 'content_angle_example' # str |  (optional)
    filter = ['filter_example'] # List[str] |  (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Site Audit Pages
        api_response = api_instance.list_site_audit_pages(domain_id, workspace_id, run_id=run_id, sort=sort, descending=descending, search=search, page_type=page_type, content_format=content_format, content_angle=content_angle, filter=filter, limit=limit, offset=offset)
        print("The response of AmICitedSiteAuditApi->list_site_audit_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_site_audit_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **run_id** | **str**|  | [optional] 
 **sort** | **str**|  | [optional] [default to pagerank]
 **descending** | **bool**|  | [optional] [default to True]
 **search** | **str**|  | [optional] 
 **page_type** | **str**|  | [optional] 
 **content_format** | **str**|  | [optional] 
 **content_angle** | **str**|  | [optional] 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**SiteAuditPagesResponse**](SiteAuditPagesResponse.md)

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

# **list_site_audit_rule_links**
> SiteAuditRuleLinksResponse list_site_audit_rule_links(domain_id, workspace_id, filter=filter, run_id=run_id, rule_id=rule_id, authored_only=authored_only, sort=sort, descending=descending, limit=limit, offset=offset)

List Site Audit Rule Links

List internal edges, decorated with the link-building rule behind each.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_rule_links_response import SiteAuditRuleLinksResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    run_id = 'run_id_example' # str |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    authored_only = True # bool |  (optional) (default to True)
    sort = 'links' # str |  (optional) (default to 'links')
    descending = True # bool |  (optional) (default to True)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Site Audit Rule Links
        api_response = api_instance.list_site_audit_rule_links(domain_id, workspace_id, filter=filter, run_id=run_id, rule_id=rule_id, authored_only=authored_only, sort=sort, descending=descending, limit=limit, offset=offset)
        print("The response of AmICitedSiteAuditApi->list_site_audit_rule_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_site_audit_rule_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **run_id** | **str**|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **authored_only** | **bool**|  | [optional] [default to True]
 **sort** | **str**|  | [optional] [default to &#39;links&#39;]
 **descending** | **bool**|  | [optional] [default to True]
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**SiteAuditRuleLinksResponse**](SiteAuditRuleLinksResponse.md)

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

# **list_site_audit_runs**
> SiteAuditRunsResponse list_site_audit_runs(domain_id, workspace_id, limit=limit, offset=offset)

List Site Audit Runs

List the domain's scheduled, active, and completed scans.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_runs_response import SiteAuditRunsResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Site Audit Runs
        api_response = api_instance.list_site_audit_runs(domain_id, workspace_id, limit=limit, offset=offset)
        print("The response of AmICitedSiteAuditApi->list_site_audit_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->list_site_audit_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**SiteAuditRunsResponse**](SiteAuditRunsResponse.md)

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

# **quote_site_audit**
> SiteAuditQuoteResponse quote_site_audit(domain_id, workspace_id, site_audit_quote_request)

Quote Site Audit

Price a scan before it is confirmed or scheduled.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_quote_request import SiteAuditQuoteRequest
from flowhunt.models.site_audit_quote_response import SiteAuditQuoteResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    site_audit_quote_request = flowhunt.SiteAuditQuoteRequest() # SiteAuditQuoteRequest | 

    try:
        # Quote Site Audit
        api_response = api_instance.quote_site_audit(domain_id, workspace_id, site_audit_quote_request)
        print("The response of AmICitedSiteAuditApi->quote_site_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->quote_site_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **site_audit_quote_request** | [**SiteAuditQuoteRequest**](SiteAuditQuoteRequest.md)|  | 

### Return type

[**SiteAuditQuoteResponse**](SiteAuditQuoteResponse.md)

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

# **read_site_audit_sitemap_discovery**
> SiteAuditSitemapDiscoveryResponse read_site_audit_sitemap_discovery(domain_id, discovery_id, workspace_id, site_audit_sitemap_read_request)

Read Site Audit Sitemap Discovery

Read selected discovered files, optionally retrying failed files.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_sitemap_discovery_response import SiteAuditSitemapDiscoveryResponse
from flowhunt.models.site_audit_sitemap_read_request import SiteAuditSitemapReadRequest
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    discovery_id = 'discovery_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    site_audit_sitemap_read_request = flowhunt.SiteAuditSitemapReadRequest() # SiteAuditSitemapReadRequest | 

    try:
        # Read Site Audit Sitemap Discovery
        api_response = api_instance.read_site_audit_sitemap_discovery(domain_id, discovery_id, workspace_id, site_audit_sitemap_read_request)
        print("The response of AmICitedSiteAuditApi->read_site_audit_sitemap_discovery:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->read_site_audit_sitemap_discovery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **discovery_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **site_audit_sitemap_read_request** | [**SiteAuditSitemapReadRequest**](SiteAuditSitemapReadRequest.md)|  | 

### Return type

[**SiteAuditSitemapDiscoveryResponse**](SiteAuditSitemapDiscoveryResponse.md)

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

# **run_site_audit_now**
> SiteAuditRunSchema run_site_audit_now(domain_id, run_id, workspace_id)

Run Site Audit Now

Start a scheduled periodic scan once now; the schedule stays as it is.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_run_schema import SiteAuditRunSchema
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Run Site Audit Now
        api_response = api_instance.run_site_audit_now(domain_id, run_id, workspace_id)
        print("The response of AmICitedSiteAuditApi->run_site_audit_now:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->run_site_audit_now: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**SiteAuditRunSchema**](SiteAuditRunSchema.md)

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

# **stop_site_audit**
> SiteAuditStopResponse stop_site_audit(domain_id, run_id, workspace_id)

Stop Site Audit

Request a graceful stop for one active scan.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.site_audit_stop_response import SiteAuditStopResponse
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
    api_instance = flowhunt.AmICitedSiteAuditApi(api_client)
    domain_id = 'domain_id_example' # str | 
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Stop Site Audit
        api_response = api_instance.stop_site_audit(domain_id, run_id, workspace_id)
        print("The response of AmICitedSiteAuditApi->stop_site_audit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSiteAuditApi->stop_site_audit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**SiteAuditStopResponse**](SiteAuditStopResponse.md)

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

