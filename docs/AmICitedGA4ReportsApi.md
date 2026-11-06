# flowhunt.AmICitedGA4ReportsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_acquisition_queries**](AmICitedGA4ReportsApi.md#get_acquisition_queries) | **GET** /v2/amicited/ga4-reports/acquisition-revenue/queries | Get Acquisition Queries
[**get_acquisition_revenue**](AmICitedGA4ReportsApi.md#get_acquisition_revenue) | **GET** /v2/amicited/ga4-reports/acquisition-revenue | Get Acquisition Revenue
[**get_campaign_performance_time_series**](AmICitedGA4ReportsApi.md#get_campaign_performance_time_series) | **GET** /v2/amicited/ga4-reports/campaign-performance/time-series | Get Campaign Performance Time Series
[**get_conversions_location_time_series**](AmICitedGA4ReportsApi.md#get_conversions_location_time_series) | **GET** /v2/amicited/ga4-reports/conversions-location/time-series | Get Conversions Location Time Series
[**get_ga4_attribution**](AmICitedGA4ReportsApi.md#get_ga4_attribution) | **GET** /v2/amicited/ga4-reports/attribution | Get Ga4 Attribution
[**get_ga4_campaign_performance**](AmICitedGA4ReportsApi.md#get_ga4_campaign_performance) | **GET** /v2/amicited/ga4-reports/campaign-performance | Get Ga4 Campaign Performance
[**get_ga4_conversions_location**](AmICitedGA4ReportsApi.md#get_ga4_conversions_location) | **GET** /v2/amicited/ga4-reports/conversions-location | Get Ga4 Conversions Location
[**get_ga4_landing_pages**](AmICitedGA4ReportsApi.md#get_ga4_landing_pages) | **GET** /v2/amicited/ga4-reports/landing-pages | Get Ga4 Landing Pages
[**get_landing_page_time_series**](AmICitedGA4ReportsApi.md#get_landing_page_time_series) | **GET** /v2/amicited/ga4-reports/landing-pages/time-series | Get Landing Page Time Series


# **get_acquisition_queries**
> AmICitedGA4AcquisitionQueriesResponse get_acquisition_queries(workspace_id, domain_id, start_date, end_date, outcome_window_days=outcome_window_days, pages=pages)

Get Acquisition Queries

Return organic queries carrying their share of acquisition value.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_acquisition_queries_response import AmICitedGA4AcquisitionQueriesResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    outcome_window_days = 90 # int |  (optional) (default to 90)
    pages = ['pages_example'] # List[str] |  (optional)

    try:
        # Get Acquisition Queries
        api_response = api_instance.get_acquisition_queries(workspace_id, domain_id, start_date, end_date, outcome_window_days=outcome_window_days, pages=pages)
        print("The response of AmICitedGA4ReportsApi->get_acquisition_queries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_acquisition_queries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **outcome_window_days** | **int**|  | [optional] [default to 90]
 **pages** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AmICitedGA4AcquisitionQueriesResponse**](AmICitedGA4AcquisitionQueriesResponse.md)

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

# **get_acquisition_revenue**
> AmICitedGA4AcquisitionRevenueResponse get_acquisition_revenue(workspace_id, domain_id, start_date, end_date, outcome_window_days=outcome_window_days, channels=channels, pages=pages)

Get Acquisition Revenue

Return entry URLs ranked by what their acquired visitors bought.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_acquisition_revenue_response import AmICitedGA4AcquisitionRevenueResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    outcome_window_days = 90 # int |  (optional) (default to 90)
    channels = ['channels_example'] # List[str] |  (optional)
    pages = ['pages_example'] # List[str] |  (optional)

    try:
        # Get Acquisition Revenue
        api_response = api_instance.get_acquisition_revenue(workspace_id, domain_id, start_date, end_date, outcome_window_days=outcome_window_days, channels=channels, pages=pages)
        print("The response of AmICitedGA4ReportsApi->get_acquisition_revenue:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_acquisition_revenue: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **outcome_window_days** | **int**|  | [optional] [default to 90]
 **channels** | [**List[str]**](str.md)|  | [optional] 
 **pages** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AmICitedGA4AcquisitionRevenueResponse**](AmICitedGA4AcquisitionRevenueResponse.md)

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

# **get_campaign_performance_time_series**
> AmICitedGA4CampaignPerformanceTimeSeriesResponse get_campaign_performance_time_series(workspace_id, domain_id, start_date, end_date, campaign_ids=campaign_ids)

Get Campaign Performance Time Series

Return daily, reporting-currency campaign performance figures.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_campaign_performance_time_series_response import AmICitedGA4CampaignPerformanceTimeSeriesResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    campaign_ids = ['campaign_ids_example'] # List[str] |  (optional)

    try:
        # Get Campaign Performance Time Series
        api_response = api_instance.get_campaign_performance_time_series(workspace_id, domain_id, start_date, end_date, campaign_ids=campaign_ids)
        print("The response of AmICitedGA4ReportsApi->get_campaign_performance_time_series:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_campaign_performance_time_series: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **campaign_ids** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AmICitedGA4CampaignPerformanceTimeSeriesResponse**](AmICitedGA4CampaignPerformanceTimeSeriesResponse.md)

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

# **get_conversions_location_time_series**
> AmICitedGA4ConversionsLocationTimeSeriesResponse get_conversions_location_time_series(workspace_id, domain_id, start_date, end_date, country_codes=country_codes)

Get Conversions Location Time Series

Return daily, reporting-currency conversion-location figures.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_conversions_location_time_series_response import AmICitedGA4ConversionsLocationTimeSeriesResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    country_codes = ['country_codes_example'] # List[str] |  (optional)

    try:
        # Get Conversions Location Time Series
        api_response = api_instance.get_conversions_location_time_series(workspace_id, domain_id, start_date, end_date, country_codes=country_codes)
        print("The response of AmICitedGA4ReportsApi->get_conversions_location_time_series:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_conversions_location_time_series: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **country_codes** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AmICitedGA4ConversionsLocationTimeSeriesResponse**](AmICitedGA4ConversionsLocationTimeSeriesResponse.md)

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

# **get_ga4_attribution**
> AmICitedGA4ReportResponse get_ga4_attribution(workspace_id, domain_id, start_date, end_date, model=model)

Get Ga4 Attribution

Return one partition-bounded GA4 summary report.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_report_response import AmICitedGA4ReportResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    model = last_touch # str |  (optional) (default to last_touch)

    try:
        # Get Ga4 Attribution
        api_response = api_instance.get_ga4_attribution(workspace_id, domain_id, start_date, end_date, model=model)
        print("The response of AmICitedGA4ReportsApi->get_ga4_attribution:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_ga4_attribution: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **model** | **str**|  | [optional] [default to last_touch]

### Return type

[**AmICitedGA4ReportResponse**](AmICitedGA4ReportResponse.md)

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

# **get_ga4_campaign_performance**
> AmICitedGA4ReportResponse get_ga4_campaign_performance(workspace_id, domain_id, start_date, end_date, model=model)

Get Ga4 Campaign Performance

Return one partition-bounded GA4 summary report.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_report_response import AmICitedGA4ReportResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    model = last_touch # str |  (optional) (default to last_touch)

    try:
        # Get Ga4 Campaign Performance
        api_response = api_instance.get_ga4_campaign_performance(workspace_id, domain_id, start_date, end_date, model=model)
        print("The response of AmICitedGA4ReportsApi->get_ga4_campaign_performance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_ga4_campaign_performance: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **model** | **str**|  | [optional] [default to last_touch]

### Return type

[**AmICitedGA4ReportResponse**](AmICitedGA4ReportResponse.md)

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

# **get_ga4_conversions_location**
> AmICitedGA4ReportResponse get_ga4_conversions_location(workspace_id, domain_id, start_date, end_date, model=model)

Get Ga4 Conversions Location

Return one partition-bounded GA4 summary report.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_report_response import AmICitedGA4ReportResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    model = last_touch # str |  (optional) (default to last_touch)

    try:
        # Get Ga4 Conversions Location
        api_response = api_instance.get_ga4_conversions_location(workspace_id, domain_id, start_date, end_date, model=model)
        print("The response of AmICitedGA4ReportsApi->get_ga4_conversions_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_ga4_conversions_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **model** | **str**|  | [optional] [default to last_touch]

### Return type

[**AmICitedGA4ReportResponse**](AmICitedGA4ReportResponse.md)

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

# **get_ga4_landing_pages**
> AmICitedGA4ReportResponse get_ga4_landing_pages(workspace_id, domain_id, start_date, end_date, model=model)

Get Ga4 Landing Pages

Return one partition-bounded GA4 summary report.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_report_response import AmICitedGA4ReportResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    model = last_touch # str |  (optional) (default to last_touch)

    try:
        # Get Ga4 Landing Pages
        api_response = api_instance.get_ga4_landing_pages(workspace_id, domain_id, start_date, end_date, model=model)
        print("The response of AmICitedGA4ReportsApi->get_ga4_landing_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_ga4_landing_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **model** | **str**|  | [optional] [default to last_touch]

### Return type

[**AmICitedGA4ReportResponse**](AmICitedGA4ReportResponse.md)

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

# **get_landing_page_time_series**
> AmICitedGA4LandingPageTimeSeriesResponse get_landing_page_time_series(workspace_id, domain_id, start_date, end_date, pages=pages)

Get Landing Page Time Series

Return daily, reporting-currency landing-page figures.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_landing_page_time_series_response import AmICitedGA4LandingPageTimeSeriesResponse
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
    api_instance = flowhunt.AmICitedGA4ReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    pages = ['pages_example'] # List[str] |  (optional)

    try:
        # Get Landing Page Time Series
        api_response = api_instance.get_landing_page_time_series(workspace_id, domain_id, start_date, end_date, pages=pages)
        print("The response of AmICitedGA4ReportsApi->get_landing_page_time_series:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4ReportsApi->get_landing_page_time_series: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **pages** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AmICitedGA4LandingPageTimeSeriesResponse**](AmICitedGA4LandingPageTimeSeriesResponse.md)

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

