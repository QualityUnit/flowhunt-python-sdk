# flowhunt.AmICitedLinkResearchApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_link_prospect**](AmICitedLinkResearchApi.md#add_link_prospect) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects | Add Link Prospect
[**get_authority_flow**](AmICitedLinkResearchApi.md#get_authority_flow) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/authority-flow | Get Authority Flow
[**get_broken_pages**](AmICitedLinkResearchApi.md#get_broken_pages) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Get Broken Pages
[**get_competitor_backlinks**](AmICitedLinkResearchApi.md#get_competitor_backlinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Get Competitor Backlinks
[**get_competitor_gap**](AmICitedLinkResearchApi.md#get_competitor_gap) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Get Competitor Gap
[**get_competitor_gap_pages**](AmICitedLinkResearchApi.md#get_competitor_gap_pages) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Get Competitor Gap Pages
[**get_partner_network**](AmICitedLinkResearchApi.md#get_partner_network) | **GET** /v2/amicited/domains/{domain_id}/link-research/partner-network | Get Partner Network
[**list_cited_prospects**](AmICitedLinkResearchApi.md#list_cited_prospects) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/cited | List Cited Prospects
[**list_competitor_backlink_lookups**](AmICitedLinkResearchApi.md#list_competitor_backlink_lookups) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks | List Competitor Backlink Lookups
[**list_lost_links**](AmICitedLinkResearchApi.md#list_lost_links) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/lost-links | List Lost Links
[**refresh_backlink_pages**](AmICitedLinkResearchApi.md#refresh_backlink_pages) | **POST** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Refresh Backlink Pages
[**run_competitor_backlinks**](AmICitedLinkResearchApi.md#run_competitor_backlinks) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Run Competitor Backlinks
[**run_competitor_gap**](AmICitedLinkResearchApi.md#run_competitor_gap) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Run Competitor Gap
[**run_competitor_gap_pages**](AmICitedLinkResearchApi.md#run_competitor_gap_pages) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Run Competitor Gap Pages
[**run_partner_network**](AmICitedLinkResearchApi.md#run_partner_network) | **POST** /v2/amicited/domains/{domain_id}/link-research/partner-network | Run Partner Network


# **add_link_prospect**
> LinkProspectAddResponse add_link_prospect(domain_id, workspace_id, link_prospect_add_request)

Add Link Prospect

Keep a site as a prospect partner, or return the partner offering it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_prospect_add_request import LinkProspectAddRequest
from flowhunt.models.link_prospect_add_response import LinkProspectAddResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_prospect_add_request = flowhunt.LinkProspectAddRequest() # LinkProspectAddRequest | 

    try:
        # Add Link Prospect
        api_response = api_instance.add_link_prospect(domain_id, workspace_id, link_prospect_add_request)
        print("The response of AmICitedLinkResearchApi->add_link_prospect:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->add_link_prospect: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_prospect_add_request** | [**LinkProspectAddRequest**](LinkProspectAddRequest.md)|  | 

### Return type

[**LinkProspectAddResponse**](LinkProspectAddResponse.md)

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

# **get_authority_flow**
> AuthorityFlowResponse get_authority_flow(domain_id, workspace_id)

Get Authority Flow

Return the most linked pages and the priority pages they do not link to.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.authority_flow_response import AuthorityFlowResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Authority Flow
        api_response = api_instance.get_authority_flow(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->get_authority_flow:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->get_authority_flow: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AuthorityFlowResponse**](AuthorityFlowResponse.md)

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

# **get_broken_pages**
> BrokenPagesResponse get_broken_pages(domain_id, workspace_id)

Get Broken Pages

Return the stored erroring pages that other sites link to.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.broken_pages_response import BrokenPagesResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Broken Pages
        api_response = api_instance.get_broken_pages(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->get_broken_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->get_broken_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BrokenPagesResponse**](BrokenPagesResponse.md)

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

# **get_competitor_backlinks**
> CompetitorBacklinksResponse get_competitor_backlinks(domain_id, competitor, workspace_id)

Get Competitor Backlinks

Return the stored referring sites and backlinks of one competitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_backlinks_response import CompetitorBacklinksResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    competitor = 'competitor_example' # str | Competitor domain
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Competitor Backlinks
        api_response = api_instance.get_competitor_backlinks(domain_id, competitor, workspace_id)
        print("The response of AmICitedLinkResearchApi->get_competitor_backlinks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->get_competitor_backlinks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **competitor** | **str**| Competitor domain | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorBacklinksResponse**](CompetitorBacklinksResponse.md)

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

# **get_competitor_gap**
> CompetitorGapResponse get_competitor_gap(domain_id, workspace_id)

Get Competitor Gap

Return the stored list of sites linking to competitors and not to us.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_gap_response import CompetitorGapResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Competitor Gap
        api_response = api_instance.get_competitor_gap(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->get_competitor_gap:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->get_competitor_gap: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorGapResponse**](CompetitorGapResponse.md)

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

# **get_competitor_gap_pages**
> CompetitorGapPagesResponse get_competitor_gap_pages(domain_id, site, workspace_id)

Get Competitor Gap Pages

Return the stored pages of one gap site that link to the competitors.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_gap_pages_response import CompetitorGapPagesResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    site = 'site_example' # str | Gap site
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Competitor Gap Pages
        api_response = api_instance.get_competitor_gap_pages(domain_id, site, workspace_id)
        print("The response of AmICitedLinkResearchApi->get_competitor_gap_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->get_competitor_gap_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **site** | **str**| Gap site | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorGapPagesResponse**](CompetitorGapPagesResponse.md)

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

# **get_partner_network**
> PartnerNetworkResponse get_partner_network(domain_id, workspace_id)

Get Partner Network

Return the stored map of links between partners and the domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.partner_network_response import PartnerNetworkResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Partner Network
        api_response = api_instance.get_partner_network(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->get_partner_network:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->get_partner_network: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**PartnerNetworkResponse**](PartnerNetworkResponse.md)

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

# **list_cited_prospects**
> CitedProspectsResponse list_cited_prospects(domain_id, workspace_id, start_date=start_date, end_date=end_date, offset=offset, limit=limit)

List Cited Prospects

Return third-party pages AI answers cite, most answers without us first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.cited_prospects_response import CitedProspectsResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    start_date = '2013-10-20' # date | First day; 90 days back (optional)
    end_date = '2013-10-20' # date | Last day; today (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 25 # int |  (optional) (default to 25)

    try:
        # List Cited Prospects
        api_response = api_instance.list_cited_prospects(domain_id, workspace_id, start_date=start_date, end_date=end_date, offset=offset, limit=limit)
        print("The response of AmICitedLinkResearchApi->list_cited_prospects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->list_cited_prospects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **start_date** | **date**| First day; 90 days back | [optional] 
 **end_date** | **date**| Last day; today | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 25]

### Return type

[**CitedProspectsResponse**](CitedProspectsResponse.md)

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

# **list_competitor_backlink_lookups**
> CompetitorBacklinkLookupsResponse list_competitor_backlink_lookups(domain_id, workspace_id)

List Competitor Backlink Lookups

Return the competitors with stored backlinks and the saved competitors.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_backlink_lookups_response import CompetitorBacklinkLookupsResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Competitor Backlink Lookups
        api_response = api_instance.list_competitor_backlink_lookups(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->list_competitor_backlink_lookups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->list_competitor_backlink_lookups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorBacklinkLookupsResponse**](CompetitorBacklinkLookupsResponse.md)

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

# **list_lost_links**
> LostLinksResponse list_lost_links(domain_id, workspace_id)

List Lost Links

Return lost and downgraded monitored links, most traffic first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.lost_links_response import LostLinksResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Lost Links
        api_response = api_instance.list_lost_links(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->list_lost_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->list_lost_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LostLinksResponse**](LostLinksResponse.md)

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

# **refresh_backlink_pages**
> BrokenPagesResponse refresh_backlink_pages(domain_id, workspace_id)

Refresh Backlink Pages

Read the domain's linked pages from the backlink index; costs credits.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.broken_pages_response import BrokenPagesResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Refresh Backlink Pages
        api_response = api_instance.refresh_backlink_pages(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->refresh_backlink_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->refresh_backlink_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BrokenPagesResponse**](BrokenPagesResponse.md)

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

# **run_competitor_backlinks**
> CompetitorBacklinksResponse run_competitor_backlinks(domain_id, competitor, workspace_id)

Run Competitor Backlinks

Read one competitor's backlinks from the backlink index; costs credits.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_backlinks_response import CompetitorBacklinksResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    competitor = 'competitor_example' # str | Competitor domain
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Run Competitor Backlinks
        api_response = api_instance.run_competitor_backlinks(domain_id, competitor, workspace_id)
        print("The response of AmICitedLinkResearchApi->run_competitor_backlinks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->run_competitor_backlinks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **competitor** | **str**| Competitor domain | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorBacklinksResponse**](CompetitorBacklinksResponse.md)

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

# **run_competitor_gap**
> CompetitorGapResponse run_competitor_gap(domain_id, workspace_id)

Run Competitor Gap

Read the competitor gap from the backlink index; costs credits.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_gap_response import CompetitorGapResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Run Competitor Gap
        api_response = api_instance.run_competitor_gap(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->run_competitor_gap:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->run_competitor_gap: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorGapResponse**](CompetitorGapResponse.md)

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

# **run_competitor_gap_pages**
> CompetitorGapPagesResponse run_competitor_gap_pages(domain_id, site, workspace_id)

Run Competitor Gap Pages

Read one gap site's pages from the backlink index; costs credits.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.competitor_gap_pages_response import CompetitorGapPagesResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    site = 'site_example' # str | Gap site
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Run Competitor Gap Pages
        api_response = api_instance.run_competitor_gap_pages(domain_id, site, workspace_id)
        print("The response of AmICitedLinkResearchApi->run_competitor_gap_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->run_competitor_gap_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **site** | **str**| Gap site | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CompetitorGapPagesResponse**](CompetitorGapPagesResponse.md)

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

# **run_partner_network**
> PartnerNetworkResponse run_partner_network(domain_id, workspace_id)

Run Partner Network

Scan links between partners in the backlink index; costs credits.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.partner_network_response import PartnerNetworkResponse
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
    api_instance = flowhunt.AmICitedLinkResearchApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Run Partner Network
        api_response = api_instance.run_partner_network(domain_id, workspace_id)
        print("The response of AmICitedLinkResearchApi->run_partner_network:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkResearchApi->run_partner_network: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**PartnerNetworkResponse**](PartnerNetworkResponse.md)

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

