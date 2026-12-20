# flowhunt.AmICitedCrUXApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_dashboard_summary**](AmICitedCrUXApi.md#get_dashboard_summary) | **GET** /v2/amicited/crux/dashboard-summary | Get Dashboard Summary
[**get_domain_history**](AmICitedCrUXApi.md#get_domain_history) | **GET** /v2/amicited/crux/domains/{domain_id}/history | Get Domain History
[**get_domain_import_status**](AmICitedCrUXApi.md#get_domain_import_status) | **GET** /v2/amicited/crux/domains/{domain_id}/import-status | Get Domain Import Status
[**get_domain_performance_impact**](AmICitedCrUXApi.md#get_domain_performance_impact) | **GET** /v2/amicited/crux/domains/{domain_id}/performance-impact | Get Domain Performance Impact
[**get_prompt_performance_impact**](AmICitedCrUXApi.md#get_prompt_performance_impact) | **GET** /v2/amicited/crux/prompts/{prompt_id}/performance-impact | Get Prompt Performance Impact
[**get_url_web_vitals**](AmICitedCrUXApi.md#get_url_web_vitals) | **GET** /v2/amicited/crux/domains/{domain_id}/url-web-vitals | Get Url Web Vitals
[**trigger_domain_import**](AmICitedCrUXApi.md#trigger_domain_import) | **POST** /v2/amicited/crux/domains/{domain_id}/import | Trigger Domain Import


# **get_dashboard_summary**
> CruxDashboardSummaryResponse get_dashboard_summary(workspace_id, domain_id)

Get Dashboard Summary

CrUX homepage summary for the domain dashboard.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_dashboard_summary_response import CruxDashboardSummaryResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to summarise

    try:
        # Get Dashboard Summary
        api_response = api_instance.get_dashboard_summary(workspace_id, domain_id)
        print("The response of AmICitedCrUXApi->get_dashboard_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->get_dashboard_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to summarise | 

### Return type

[**CruxDashboardSummaryResponse**](CruxDashboardSummaryResponse.md)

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

# **get_domain_history**
> CruxHistoryResponse get_domain_history(domain_id, workspace_id)

Get Domain History

Live CrUX History API timeline; NEVER persisted.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_history_response import CruxHistoryResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Domain History
        api_response = api_instance.get_domain_history(domain_id, workspace_id)
        print("The response of AmICitedCrUXApi->get_domain_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->get_domain_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CruxHistoryResponse**](CruxHistoryResponse.md)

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

# **get_domain_import_status**
> CruxImportStatusResponse get_domain_import_status(domain_id, workspace_id)

Get Domain Import Status

Whether the domain's CrUX web-vitals import has run, and when last.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_import_status_response import CruxImportStatusResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Domain Import Status
        api_response = api_instance.get_domain_import_status(domain_id, workspace_id)
        print("The response of AmICitedCrUXApi->get_domain_import_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->get_domain_import_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CruxImportStatusResponse**](CruxImportStatusResponse.md)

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

# **get_domain_performance_impact**
> CruxPerformanceImpactResponse get_domain_performance_impact(domain_id, workspace_id)

Get Domain Performance Impact

Domain-wide performance-impact rows across all of the domain's prompts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_performance_impact_response import CruxPerformanceImpactResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Domain Performance Impact
        api_response = api_instance.get_domain_performance_impact(domain_id, workspace_id)
        print("The response of AmICitedCrUXApi->get_domain_performance_impact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->get_domain_performance_impact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CruxPerformanceImpactResponse**](CruxPerformanceImpactResponse.md)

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

# **get_prompt_performance_impact**
> CruxPerformanceImpactResponse get_prompt_performance_impact(prompt_id, workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date)

Get Prompt Performance Impact

Heatmap rows for a prompt's cited URLs with stored CrUX data, over the
prompt detail's window when one is given.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_performance_impact_response import CruxPerformanceImpactResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain the prompt belongs to
    days = 56 # int | Window size ending today (UTC); omitted, the latest citations. (optional)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)

    try:
        # Get Prompt Performance Impact
        api_response = api_instance.get_prompt_performance_impact(prompt_id, workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedCrUXApi->get_prompt_performance_impact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->get_prompt_performance_impact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain the prompt belongs to | 
 **days** | **int**| Window size ending today (UTC); omitted, the latest citations. | [optional] 
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 

### Return type

[**CruxPerformanceImpactResponse**](CruxPerformanceImpactResponse.md)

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

# **get_url_web_vitals**
> CruxUrlWebVitalsResponse get_url_web_vitals(domain_id, url, workspace_id)

Get Url Web Vitals

Stored Core Web Vitals for one URL, falling back to its origin.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_url_web_vitals_response import CruxUrlWebVitalsResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    domain_id = 'domain_id_example' # str | 
    url = 'url_example' # str | URL to read field data for
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Url Web Vitals
        api_response = api_instance.get_url_web_vitals(domain_id, url, workspace_id)
        print("The response of AmICitedCrUXApi->get_url_web_vitals:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->get_url_web_vitals: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **url** | **str**| URL to read field data for | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CruxUrlWebVitalsResponse**](CruxUrlWebVitalsResponse.md)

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

# **trigger_domain_import**
> CruxImportTriggerResponse trigger_domain_import(domain_id, workspace_id)

Trigger Domain Import

Manually (re-)schedule the CrUX web-vitals import for this domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.crux_import_trigger_response import CruxImportTriggerResponse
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
    api_instance = flowhunt.AmICitedCrUXApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Trigger Domain Import
        api_response = api_instance.trigger_domain_import(domain_id, workspace_id)
        print("The response of AmICitedCrUXApi->trigger_domain_import:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCrUXApi->trigger_domain_import: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**CruxImportTriggerResponse**](CruxImportTriggerResponse.md)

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

