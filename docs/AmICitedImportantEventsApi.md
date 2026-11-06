# flowhunt.AmICitedImportantEventsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_important_event_countries**](AmICitedImportantEventsApi.md#get_important_event_countries) | **GET** /v2/amicited/important-events/countries | Get Important Event Countries
[**get_important_event_impact**](AmICitedImportantEventsApi.md#get_important_event_impact) | **GET** /v2/amicited/important-events/impact | Get Important Event Impact
[**get_important_event_impact_batch**](AmICitedImportantEventsApi.md#get_important_event_impact_batch) | **GET** /v2/amicited/important-events/impact/batch | Get Important Event Impact Batch
[**get_important_event_impact_metrics**](AmICitedImportantEventsApi.md#get_important_event_impact_metrics) | **GET** /v2/amicited/important-events/impact/metrics | Get Important Event Impact Metrics
[**get_important_event_profile**](AmICitedImportantEventsApi.md#get_important_event_profile) | **GET** /v2/amicited/important-events/profile | Get Important Event Profile
[**get_important_events**](AmICitedImportantEventsApi.md#get_important_events) | **GET** /v2/amicited/important-events | Get Important Events
[**update_important_event_profile**](AmICitedImportantEventsApi.md#update_important_event_profile) | **PUT** /v2/amicited/important-events/profile | Update Important Event Profile


# **get_important_event_countries**
> ImportantEventCountriesResponse get_important_event_countries(workspace_id, domain_id)

Get Important Event Countries

Return the Nager.Date supported-country catalog for the picker.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.important_event_countries_response import ImportantEventCountriesResponse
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Important Event Countries
        api_response = api_instance.get_important_event_countries(workspace_id, domain_id)
        print("The response of AmICitedImportantEventsApi->get_important_event_countries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->get_important_event_countries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**ImportantEventCountriesResponse**](ImportantEventCountriesResponse.md)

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

# **get_important_event_impact**
> ImportantEventImpactResponse get_important_event_impact(workspace_id, domain_id, event_key, event_date, metric_key=metric_key, country_code=country_code, geography=geography, lead_days=lead_days, after_days=after_days, yoy=yoy)

Get Important Event Impact

Return one event's associated change on one metric, over one window.

This is an association, not a causal verdict: ``status`` and ``reason``
say plainly when the comparison is not yet ready, not fully covered, or
not measurable for the requested geography.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.impact_geography import ImpactGeography
from flowhunt.models.important_event_impact_response import ImportantEventImpactResponse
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    event_key = 'event_key_example' # str | 
    event_date = '2013-10-20' # date | 
    metric_key = ['metric_key_example'] # List[str] |  (optional)
    country_code = 'country_code_example' # str |  (optional)
    geography = flowhunt.ImpactGeography() # ImpactGeography |  (optional)
    lead_days = 56 # int |  (optional)
    after_days = 56 # int |  (optional)
    yoy = True # bool |  (optional) (default to True)

    try:
        # Get Important Event Impact
        api_response = api_instance.get_important_event_impact(workspace_id, domain_id, event_key, event_date, metric_key=metric_key, country_code=country_code, geography=geography, lead_days=lead_days, after_days=after_days, yoy=yoy)
        print("The response of AmICitedImportantEventsApi->get_important_event_impact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->get_important_event_impact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **event_key** | **str**|  | 
 **event_date** | **date**|  | 
 **metric_key** | [**List[str]**](str.md)|  | [optional] 
 **country_code** | **str**|  | [optional] 
 **geography** | [**ImpactGeography**](.md)|  | [optional] 
 **lead_days** | **int**|  | [optional] 
 **after_days** | **int**|  | [optional] 
 **yoy** | **bool**|  | [optional] [default to True]

### Return type

[**ImportantEventImpactResponse**](ImportantEventImpactResponse.md)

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

# **get_important_event_impact_batch**
> ImportantEventImpactBatchResponse get_important_event_impact_batch(workspace_id, domain_id, start_date, end_date, metric_key, country_code=country_code, source=source, include_search_incidents=include_search_incidents)

Get Important Event Impact Batch

Return every event's before/after association for one metric, in one pass.

For the report list and the calendar, not the full panel: one metric,
kind-default windows, no year-over-year -- see the application service
for the read-count bound this holds to.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.important_event_impact_batch_response import ImportantEventImpactBatchResponse
from flowhunt.models.important_event_source import ImportantEventSource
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    metric_key = 'metric_key_example' # str | 
    country_code = ['country_code_example'] # List[str] |  (optional)
    source = [flowhunt.ImportantEventSource()] # List[ImportantEventSource] |  (optional)
    include_search_incidents = False # bool |  (optional) (default to False)

    try:
        # Get Important Event Impact Batch
        api_response = api_instance.get_important_event_impact_batch(workspace_id, domain_id, start_date, end_date, metric_key, country_code=country_code, source=source, include_search_incidents=include_search_incidents)
        print("The response of AmICitedImportantEventsApi->get_important_event_impact_batch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->get_important_event_impact_batch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **metric_key** | **str**|  | 
 **country_code** | [**List[str]**](str.md)|  | [optional] 
 **source** | [**List[ImportantEventSource]**](ImportantEventSource.md)|  | [optional] 
 **include_search_incidents** | **bool**|  | [optional] [default to False]

### Return type

[**ImportantEventImpactBatchResponse**](ImportantEventImpactBatchResponse.md)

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

# **get_important_event_impact_metrics**
> ImportantEventImpactMetricsResponse get_important_event_impact_metrics(workspace_id, domain_id)

Get Important Event Impact Metrics

Return the metrics this domain can measure event impact for.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.important_event_impact_metrics_response import ImportantEventImpactMetricsResponse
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Important Event Impact Metrics
        api_response = api_instance.get_important_event_impact_metrics(workspace_id, domain_id)
        print("The response of AmICitedImportantEventsApi->get_important_event_impact_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->get_important_event_impact_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**ImportantEventImpactMetricsResponse**](ImportantEventImpactMetricsResponse.md)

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

# **get_important_event_profile**
> AmICitedImportantEventProfileResponse get_important_event_profile(workspace_id, domain_id)

Get Important Event Profile

Return the domain's saved markets and alert settings, or the empty default.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_important_event_profile_response import AmICitedImportantEventProfileResponse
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Important Event Profile
        api_response = api_instance.get_important_event_profile(workspace_id, domain_id)
        print("The response of AmICitedImportantEventsApi->get_important_event_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->get_important_event_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**AmICitedImportantEventProfileResponse**](AmICitedImportantEventProfileResponse.md)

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

# **get_important_events**
> ImportantEventsResponse get_important_events(workspace_id, domain_id, start_date, end_date, country_code=country_code, subdivision_code=subdivision_code, source=source, holiday_type=holiday_type, national_only=national_only, include_search_incidents=include_search_incidents)

Get Important Events

Return every public holiday and Google Search ranking update in the window.

Empty ``country_code`` is valid: Nager then contributes nothing and only
Google's global feed (when requested) is read. ``partial=true`` marks a
response where at least one requested slice came back stale or
incomplete; a 503 means every requested slice failed outright.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.important_event_source import ImportantEventSource
from flowhunt.models.important_events_response import ImportantEventsResponse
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    country_code = ['country_code_example'] # List[str] |  (optional)
    subdivision_code = ['subdivision_code_example'] # List[str] |  (optional)
    source = [flowhunt.ImportantEventSource()] # List[ImportantEventSource] |  (optional)
    holiday_type = ['holiday_type_example'] # List[str] |  (optional)
    national_only = False # bool |  (optional) (default to False)
    include_search_incidents = False # bool |  (optional) (default to False)

    try:
        # Get Important Events
        api_response = api_instance.get_important_events(workspace_id, domain_id, start_date, end_date, country_code=country_code, subdivision_code=subdivision_code, source=source, holiday_type=holiday_type, national_only=national_only, include_search_incidents=include_search_incidents)
        print("The response of AmICitedImportantEventsApi->get_important_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->get_important_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **country_code** | [**List[str]**](str.md)|  | [optional] 
 **subdivision_code** | [**List[str]**](str.md)|  | [optional] 
 **source** | [**List[ImportantEventSource]**](ImportantEventSource.md)|  | [optional] 
 **holiday_type** | [**List[str]**](str.md)|  | [optional] 
 **national_only** | **bool**|  | [optional] [default to False]
 **include_search_incidents** | **bool**|  | [optional] [default to False]

### Return type

[**ImportantEventsResponse**](ImportantEventsResponse.md)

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

# **update_important_event_profile**
> AmICitedImportantEventProfileResponse update_important_event_profile(workspace_id, domain_id, am_i_cited_important_event_profile_update_request)

Update Important Event Profile

Save the domain's markets and alert settings.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_important_event_profile_response import AmICitedImportantEventProfileResponse
from flowhunt.models.am_i_cited_important_event_profile_update_request import AmICitedImportantEventProfileUpdateRequest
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
    api_instance = flowhunt.AmICitedImportantEventsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Exact domain scope
    am_i_cited_important_event_profile_update_request = flowhunt.AmICitedImportantEventProfileUpdateRequest() # AmICitedImportantEventProfileUpdateRequest | 

    try:
        # Update Important Event Profile
        api_response = api_instance.update_important_event_profile(workspace_id, domain_id, am_i_cited_important_event_profile_update_request)
        print("The response of AmICitedImportantEventsApi->update_important_event_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedImportantEventsApi->update_important_event_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Exact domain scope | 
 **am_i_cited_important_event_profile_update_request** | [**AmICitedImportantEventProfileUpdateRequest**](AmICitedImportantEventProfileUpdateRequest.md)|  | 

### Return type

[**AmICitedImportantEventProfileResponse**](AmICitedImportantEventProfileResponse.md)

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

