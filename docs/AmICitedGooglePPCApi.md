# flowhunt.AmICitedGooglePPCApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_google_ppc_campaigns**](AmICitedGooglePPCApi.md#get_google_ppc_campaigns) | **GET** /v2/amicited/google-ppc-platform/campaigns | Get Google Ppc Campaigns
[**get_google_ppc_countries**](AmICitedGooglePPCApi.md#get_google_ppc_countries) | **GET** /v2/amicited/google-ppc-platform/countries | Get Google Ppc Countries
[**get_google_ppc_devices**](AmICitedGooglePPCApi.md#get_google_ppc_devices) | **GET** /v2/amicited/google-ppc-platform/devices | Get Google Ppc Devices
[**get_google_ppc_keyword_graph**](AmICitedGooglePPCApi.md#get_google_ppc_keyword_graph) | **GET** /v2/amicited/google-ppc-platform/keyword-graph | Get Google Ppc Keyword Graph
[**get_google_ppc_keywords**](AmICitedGooglePPCApi.md#get_google_ppc_keywords) | **GET** /v2/amicited/google-ppc-platform/keywords | Get Google Ppc Keywords
[**get_google_ppc_overview**](AmICitedGooglePPCApi.md#get_google_ppc_overview) | **GET** /v2/amicited/google-ppc-platform/overview | Get Google Ppc Overview
[**get_google_ppc_search_terms**](AmICitedGooglePPCApi.md#get_google_ppc_search_terms) | **GET** /v2/amicited/google-ppc-platform/search-terms | Get Google Ppc Search Terms


# **get_google_ppc_campaigns**
> GooglePPCCampaignsResponse get_google_ppc_campaigns(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)

Get Google Ppc Campaigns

Return read-only campaign and ad-group rollups.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_ppc_campaigns_response import GooglePPCCampaignsResponse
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)

    try:
        # Get Google Ppc Campaigns
        api_response = api_instance.get_google_ppc_campaigns(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_campaigns: %s\n" % e)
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

### Return type

[**GooglePPCCampaignsResponse**](GooglePPCCampaignsResponse.md)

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

# **get_google_ppc_countries**
> GooglePPCBreakdownPageResponse get_google_ppc_countries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id, status=status, min_spend_micros=min_spend_micros, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Google Ppc Countries

Return paid metrics rolled up by country.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.google_ppc_breakdown_page_response import GooglePPCBreakdownPageResponse
from flowhunt.models.paid_breakdown_sort import PaidBreakdownSort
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)
    ad_group_id = 'ad_group_id_example' # str |  (optional)
    status = 'status_example' # str |  (optional)
    min_spend_micros = 0 # int |  (optional) (default to 0)
    search = 'search_example' # str |  (optional)
    sort_by = flowhunt.PaidBreakdownSort() # PaidBreakdownSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Google Ppc Countries
        api_response = api_instance.get_google_ppc_countries(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id, status=status, min_spend_micros=min_spend_micros, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_countries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_countries: %s\n" % e)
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
 **campaign_id** | **str**|  | [optional] 
 **ad_group_id** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **min_spend_micros** | **int**|  | [optional] [default to 0]
 **search** | **str**|  | [optional] 
 **sort_by** | [**PaidBreakdownSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GooglePPCBreakdownPageResponse**](GooglePPCBreakdownPageResponse.md)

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

# **get_google_ppc_devices**
> GooglePPCBreakdownPageResponse get_google_ppc_devices(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id, status=status, min_spend_micros=min_spend_micros, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Google Ppc Devices

Return paid metrics rolled up by device.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.google_ppc_breakdown_page_response import GooglePPCBreakdownPageResponse
from flowhunt.models.paid_breakdown_sort import PaidBreakdownSort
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)
    ad_group_id = 'ad_group_id_example' # str |  (optional)
    status = 'status_example' # str |  (optional)
    min_spend_micros = 0 # int |  (optional) (default to 0)
    search = 'search_example' # str |  (optional)
    sort_by = flowhunt.PaidBreakdownSort() # PaidBreakdownSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Google Ppc Devices
        api_response = api_instance.get_google_ppc_devices(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id, status=status, min_spend_micros=min_spend_micros, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_devices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_devices: %s\n" % e)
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
 **campaign_id** | **str**|  | [optional] 
 **ad_group_id** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **min_spend_micros** | **int**|  | [optional] [default to 0]
 **search** | **str**|  | [optional] 
 **sort_by** | [**PaidBreakdownSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GooglePPCBreakdownPageResponse**](GooglePPCBreakdownPageResponse.md)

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

# **get_google_ppc_keyword_graph**
> GooglePPCKeywordGraphResponse get_google_ppc_keyword_graph(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id)

Get Google Ppc Keyword Graph

Return keywords and the search terms they matched, as a graph.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_ppc_keyword_graph_response import GooglePPCKeywordGraphResponse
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)
    ad_group_id = 'ad_group_id_example' # str |  (optional)

    try:
        # Get Google Ppc Keyword Graph
        api_response = api_instance.get_google_ppc_keyword_graph(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_keyword_graph:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_keyword_graph: %s\n" % e)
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
 **campaign_id** | **str**|  | [optional] 
 **ad_group_id** | **str**|  | [optional] 

### Return type

[**GooglePPCKeywordGraphResponse**](GooglePPCKeywordGraphResponse.md)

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

# **get_google_ppc_keywords**
> GooglePPCKeywordPageResponse get_google_ppc_keywords(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id, status=status, min_spend_micros=min_spend_micros, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Google Ppc Keywords

Return a server-filtered and sorted paid-keyword page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.google_ppc_keyword_page_response import GooglePPCKeywordPageResponse
from flowhunt.models.paid_keyword_sort import PaidKeywordSort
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)
    ad_group_id = 'ad_group_id_example' # str |  (optional)
    status = 'status_example' # str |  (optional)
    min_spend_micros = 0 # int |  (optional) (default to 0)
    search = 'search_example' # str |  (optional)
    sort_by = flowhunt.PaidKeywordSort() # PaidKeywordSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Google Ppc Keywords
        api_response = api_instance.get_google_ppc_keywords(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, ad_group_id=ad_group_id, status=status, min_spend_micros=min_spend_micros, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_keywords:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_keywords: %s\n" % e)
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
 **campaign_id** | **str**|  | [optional] 
 **ad_group_id** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **min_spend_micros** | **int**|  | [optional] [default to 0]
 **search** | **str**|  | [optional] 
 **sort_by** | [**PaidKeywordSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GooglePPCKeywordPageResponse**](GooglePPCKeywordPageResponse.md)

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

# **get_google_ppc_overview**
> GooglePPCOverviewResponse get_google_ppc_overview(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)

Get Google Ppc Overview

Return Google PPC totals and daily trends.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_ppc_overview_response import GooglePPCOverviewResponse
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)

    try:
        # Get Google Ppc Overview
        api_response = api_instance.get_google_ppc_overview(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_overview: %s\n" % e)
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

### Return type

[**GooglePPCOverviewResponse**](GooglePPCOverviewResponse.md)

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

# **get_google_ppc_search_terms**
> GooglePPCSearchTermPageResponse get_google_ppc_search_terms(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Google Ppc Search Terms

Return a server-filtered and sorted paid search-term page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.google_ppc_search_term_page_response import GooglePPCSearchTermPageResponse
from flowhunt.models.paid_search_term_sort import PaidSearchTermSort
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
    api_instance = flowhunt.AmICitedGooglePPCApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    search = 'search_example' # str |  (optional)
    sort_by = flowhunt.PaidSearchTermSort() # PaidSearchTermSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Google Ppc Search Terms
        api_response = api_instance.get_google_ppc_search_terms(workspace_id, domain_id, start_date, end_date, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, search=search, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedGooglePPCApi->get_google_ppc_search_terms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGooglePPCApi->get_google_ppc_search_terms: %s\n" % e)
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
 **search** | **str**|  | [optional] 
 **sort_by** | [**PaidSearchTermSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**GooglePPCSearchTermPageResponse**](GooglePPCSearchTermPageResponse.md)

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

