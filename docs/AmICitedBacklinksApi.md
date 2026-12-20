# flowhunt.AmICitedBacklinksApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_backlink_action**](AmICitedBacklinksApi.md#bulk_backlink_action) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk-action | Bulk Backlink Action
[**create_backlink**](AmICitedBacklinksApi.md#create_backlink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink
[**create_backlinks_bulk**](AmICitedBacklinksApi.md#create_backlinks_bulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk
[**delete_backlink**](AmICitedBacklinksApi.md#delete_backlink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink
[**get_backlink**](AmICitedBacklinksApi.md#get_backlink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink
[**get_backlink_organic_timeseries**](AmICitedBacklinksApi.md#get_backlink_organic_timeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries
[**get_backlink_organic_totals**](AmICitedBacklinksApi.md#get_backlink_organic_totals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals
[**get_backlink_source_metrics**](AmICitedBacklinksApi.md#get_backlink_source_metrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics
[**get_backlink_statistics**](AmICitedBacklinksApi.md#get_backlink_statistics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/statistics | Get Backlink Statistics
[**get_backlink_status_history**](AmICitedBacklinksApi.md#get_backlink_status_history) | **GET** /v2/amicited/domains/{domain_id}/backlinks/status-history | Get Backlink Status History
[**get_backlink_traffic**](AmICitedBacklinksApi.md#get_backlink_traffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic
[**get_checks**](AmICitedBacklinksApi.md#get_checks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks
[**get_daily_status**](AmICitedBacklinksApi.md#get_daily_status) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status
[**list_backlink_ids**](AmICitedBacklinksApi.md#list_backlink_ids) | **GET** /v2/amicited/domains/{domain_id}/backlinks/ids | List Backlink Ids
[**list_backlinks**](AmICitedBacklinksApi.md#list_backlinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks
[**pause_backlink**](AmICitedBacklinksApi.md#pause_backlink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink
[**refresh_backlink_source_metrics**](AmICitedBacklinksApi.md#refresh_backlink_source_metrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics
[**request_check**](AmICitedBacklinksApi.md#request_check) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check
[**resume_backlink**](AmICitedBacklinksApi.md#resume_backlink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink
[**update_backlink**](AmICitedBacklinksApi.md#update_backlink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink


# **bulk_backlink_action**
> BacklinkBulkActionResponse bulk_backlink_action(domain_id, workspace_id, backlink_bulk_action_request)

Bulk Backlink Action

Check, pause, resume, re-schedule or delete the named backlinks.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_bulk_action_request import BacklinkBulkActionRequest
from flowhunt.models.backlink_bulk_action_response import BacklinkBulkActionResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    backlink_bulk_action_request = flowhunt.BacklinkBulkActionRequest() # BacklinkBulkActionRequest | 

    try:
        # Bulk Backlink Action
        api_response = api_instance.bulk_backlink_action(domain_id, workspace_id, backlink_bulk_action_request)
        print("The response of AmICitedBacklinksApi->bulk_backlink_action:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->bulk_backlink_action: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **backlink_bulk_action_request** | [**BacklinkBulkActionRequest**](BacklinkBulkActionRequest.md)|  | 

### Return type

[**BacklinkBulkActionResponse**](BacklinkBulkActionResponse.md)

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

# **create_backlink**
> BacklinkSchema create_backlink(domain_id, workspace_id, backlink_create_request)

Create Backlink

Register one backlink for monitoring.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_create_request import BacklinkCreateRequest
from flowhunt.models.backlink_schema import BacklinkSchema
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    backlink_create_request = flowhunt.BacklinkCreateRequest() # BacklinkCreateRequest | 

    try:
        # Create Backlink
        api_response = api_instance.create_backlink(domain_id, workspace_id, backlink_create_request)
        print("The response of AmICitedBacklinksApi->create_backlink:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->create_backlink: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **backlink_create_request** | [**BacklinkCreateRequest**](BacklinkCreateRequest.md)|  | 

### Return type

[**BacklinkSchema**](BacklinkSchema.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_backlinks_bulk**
> BacklinkBulkCreateResponse create_backlinks_bulk(domain_id, workspace_id, backlink_bulk_create_request)

Create Backlinks Bulk

Register multiple backlinks for monitoring.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_bulk_create_request import BacklinkBulkCreateRequest
from flowhunt.models.backlink_bulk_create_response import BacklinkBulkCreateResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    backlink_bulk_create_request = flowhunt.BacklinkBulkCreateRequest() # BacklinkBulkCreateRequest | 

    try:
        # Create Backlinks Bulk
        api_response = api_instance.create_backlinks_bulk(domain_id, workspace_id, backlink_bulk_create_request)
        print("The response of AmICitedBacklinksApi->create_backlinks_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->create_backlinks_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **backlink_bulk_create_request** | [**BacklinkBulkCreateRequest**](BacklinkBulkCreateRequest.md)|  | 

### Return type

[**BacklinkBulkCreateResponse**](BacklinkBulkCreateResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_backlink**
> Completed delete_backlink(domain_id, backlink_id, workspace_id)

Delete Backlink

Delete a backlink monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Backlink
        api_response = api_instance.delete_backlink(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->delete_backlink:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->delete_backlink: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**Completed**](Completed.md)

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

# **get_backlink**
> BacklinkSchema get_backlink(domain_id, backlink_id, workspace_id)

Get Backlink

Return one monitored backlink.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_schema import BacklinkSchema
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Backlink
        api_response = api_instance.get_backlink(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->get_backlink:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkSchema**](BacklinkSchema.md)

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

# **get_backlink_organic_timeseries**
> BacklinkOrganicTimeseriesResponse get_backlink_organic_timeseries(domain_id, start_date, end_date, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds)

Get Backlink Organic Timeseries

Return daily organic traffic to enabled backlink destinations.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_change import BacklinkChange
from flowhunt.models.backlink_fetch_method import BacklinkFetchMethod
from flowhunt.models.backlink_link_type_filter import BacklinkLinkTypeFilter
from flowhunt.models.backlink_organic_timeseries_response import BacklinkOrganicTimeseriesResponse
from flowhunt.models.backlink_status import BacklinkStatus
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status = flowhunt.BacklinkStatus() # BacklinkStatus |  (optional)
    issue = flowhunt.Issue1() # Issue1 |  (optional)
    enabled = True # bool |  (optional)
    search = 'search_example' # str |  (optional)
    added_from = '2013-10-20' # date |  (optional)
    added_to = '2013-10-20' # date |  (optional)
    change = flowhunt.BacklinkChange() # BacklinkChange |  (optional)
    changed_from = '2013-10-20' # date |  (optional)
    changed_to = '2013-10-20' # date |  (optional)
    relevancy_min = 3.4 # float |  (optional)
    relevancy_max = 3.4 # float |  (optional)
    domain_rank_min = 56 # int |  (optional)
    domain_rank_max = 56 # int |  (optional)
    last_checked_from = '2013-10-20' # date |  (optional)
    last_checked_to = '2013-10-20' # date |  (optional)
    link_type = flowhunt.BacklinkLinkTypeFilter() # BacklinkLinkTypeFilter |  (optional)
    fetch_method = flowhunt.BacklinkFetchMethod() # BacklinkFetchMethod |  (optional)
    check_interval_seconds = 56 # int |  (optional)

    try:
        # Get Backlink Organic Timeseries
        api_response = api_instance.get_backlink_organic_timeseries(domain_id, start_date, end_date, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds)
        print("The response of AmICitedBacklinksApi->get_backlink_organic_timeseries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink_organic_timeseries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **status** | [**BacklinkStatus**](.md)|  | [optional] 
 **issue** | [**Issue1**](.md)|  | [optional] 
 **enabled** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 
 **added_from** | **date**|  | [optional] 
 **added_to** | **date**|  | [optional] 
 **change** | [**BacklinkChange**](.md)|  | [optional] 
 **changed_from** | **date**|  | [optional] 
 **changed_to** | **date**|  | [optional] 
 **relevancy_min** | **float**|  | [optional] 
 **relevancy_max** | **float**|  | [optional] 
 **domain_rank_min** | **int**|  | [optional] 
 **domain_rank_max** | **int**|  | [optional] 
 **last_checked_from** | **date**|  | [optional] 
 **last_checked_to** | **date**|  | [optional] 
 **link_type** | [**BacklinkLinkTypeFilter**](.md)|  | [optional] 
 **fetch_method** | [**BacklinkFetchMethod**](.md)|  | [optional] 
 **check_interval_seconds** | **int**|  | [optional] 

### Return type

[**BacklinkOrganicTimeseriesResponse**](BacklinkOrganicTimeseriesResponse.md)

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

# **get_backlink_organic_totals**
> BacklinkTrafficTotalsResponse get_backlink_organic_totals(domain_id, workspace_id)

Get Backlink Organic Totals

Return recent organic clicks and impressions per backlink.

Uncapped where ``/traffic`` is capped: this costs one grouped page read
per connected organic platform however many backlinks the domain has.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_traffic_totals_response import BacklinkTrafficTotalsResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Backlink Organic Totals
        api_response = api_instance.get_backlink_organic_totals(domain_id, workspace_id)
        print("The response of AmICitedBacklinksApi->get_backlink_organic_totals:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink_organic_totals: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkTrafficTotalsResponse**](BacklinkTrafficTotalsResponse.md)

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

# **get_backlink_source_metrics**
> BacklinkSourceMetricsResponse get_backlink_source_metrics(domain_id, backlink_id, workspace_id)

Get Backlink Source Metrics

Return DataForSEO metrics for a backlink's source URL.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_source_metrics_response import BacklinkSourceMetricsResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Backlink Source Metrics
        api_response = api_instance.get_backlink_source_metrics(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->get_backlink_source_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink_source_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkSourceMetricsResponse**](BacklinkSourceMetricsResponse.md)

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

# **get_backlink_statistics**
> BacklinkStatisticsResponse get_backlink_statistics(domain_id, start_date, end_date, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds)

Get Backlink Statistics

Return links added, who added them and status changes over a window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_change import BacklinkChange
from flowhunt.models.backlink_fetch_method import BacklinkFetchMethod
from flowhunt.models.backlink_link_type_filter import BacklinkLinkTypeFilter
from flowhunt.models.backlink_statistics_response import BacklinkStatisticsResponse
from flowhunt.models.backlink_status import BacklinkStatus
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status = flowhunt.BacklinkStatus() # BacklinkStatus |  (optional)
    issue = flowhunt.Issue1() # Issue1 |  (optional)
    enabled = True # bool |  (optional)
    search = 'search_example' # str |  (optional)
    added_from = '2013-10-20' # date |  (optional)
    added_to = '2013-10-20' # date |  (optional)
    change = flowhunt.BacklinkChange() # BacklinkChange |  (optional)
    changed_from = '2013-10-20' # date |  (optional)
    changed_to = '2013-10-20' # date |  (optional)
    relevancy_min = 3.4 # float |  (optional)
    relevancy_max = 3.4 # float |  (optional)
    domain_rank_min = 56 # int |  (optional)
    domain_rank_max = 56 # int |  (optional)
    last_checked_from = '2013-10-20' # date |  (optional)
    last_checked_to = '2013-10-20' # date |  (optional)
    link_type = flowhunt.BacklinkLinkTypeFilter() # BacklinkLinkTypeFilter |  (optional)
    fetch_method = flowhunt.BacklinkFetchMethod() # BacklinkFetchMethod |  (optional)
    check_interval_seconds = 56 # int |  (optional)

    try:
        # Get Backlink Statistics
        api_response = api_instance.get_backlink_statistics(domain_id, start_date, end_date, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds)
        print("The response of AmICitedBacklinksApi->get_backlink_statistics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink_statistics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **status** | [**BacklinkStatus**](.md)|  | [optional] 
 **issue** | [**Issue1**](.md)|  | [optional] 
 **enabled** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 
 **added_from** | **date**|  | [optional] 
 **added_to** | **date**|  | [optional] 
 **change** | [**BacklinkChange**](.md)|  | [optional] 
 **changed_from** | **date**|  | [optional] 
 **changed_to** | **date**|  | [optional] 
 **relevancy_min** | **float**|  | [optional] 
 **relevancy_max** | **float**|  | [optional] 
 **domain_rank_min** | **int**|  | [optional] 
 **domain_rank_max** | **int**|  | [optional] 
 **last_checked_from** | **date**|  | [optional] 
 **last_checked_to** | **date**|  | [optional] 
 **link_type** | [**BacklinkLinkTypeFilter**](.md)|  | [optional] 
 **fetch_method** | [**BacklinkFetchMethod**](.md)|  | [optional] 
 **check_interval_seconds** | **int**|  | [optional] 

### Return type

[**BacklinkStatisticsResponse**](BacklinkStatisticsResponse.md)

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

# **get_backlink_status_history**
> BacklinkStatusHistoryResponse get_backlink_status_history(domain_id, start_date, end_date, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds)

Get Backlink Status History

Return daily backlink counts by status and status-change events.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_change import BacklinkChange
from flowhunt.models.backlink_fetch_method import BacklinkFetchMethod
from flowhunt.models.backlink_link_type_filter import BacklinkLinkTypeFilter
from flowhunt.models.backlink_status import BacklinkStatus
from flowhunt.models.backlink_status_history_response import BacklinkStatusHistoryResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status = flowhunt.BacklinkStatus() # BacklinkStatus |  (optional)
    issue = flowhunt.Issue1() # Issue1 |  (optional)
    enabled = True # bool |  (optional)
    search = 'search_example' # str |  (optional)
    added_from = '2013-10-20' # date |  (optional)
    added_to = '2013-10-20' # date |  (optional)
    change = flowhunt.BacklinkChange() # BacklinkChange |  (optional)
    changed_from = '2013-10-20' # date |  (optional)
    changed_to = '2013-10-20' # date |  (optional)
    relevancy_min = 3.4 # float |  (optional)
    relevancy_max = 3.4 # float |  (optional)
    domain_rank_min = 56 # int |  (optional)
    domain_rank_max = 56 # int |  (optional)
    last_checked_from = '2013-10-20' # date |  (optional)
    last_checked_to = '2013-10-20' # date |  (optional)
    link_type = flowhunt.BacklinkLinkTypeFilter() # BacklinkLinkTypeFilter |  (optional)
    fetch_method = flowhunt.BacklinkFetchMethod() # BacklinkFetchMethod |  (optional)
    check_interval_seconds = 56 # int |  (optional)

    try:
        # Get Backlink Status History
        api_response = api_instance.get_backlink_status_history(domain_id, start_date, end_date, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds)
        print("The response of AmICitedBacklinksApi->get_backlink_status_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink_status_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **status** | [**BacklinkStatus**](.md)|  | [optional] 
 **issue** | [**Issue1**](.md)|  | [optional] 
 **enabled** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 
 **added_from** | **date**|  | [optional] 
 **added_to** | **date**|  | [optional] 
 **change** | [**BacklinkChange**](.md)|  | [optional] 
 **changed_from** | **date**|  | [optional] 
 **changed_to** | **date**|  | [optional] 
 **relevancy_min** | **float**|  | [optional] 
 **relevancy_max** | **float**|  | [optional] 
 **domain_rank_min** | **int**|  | [optional] 
 **domain_rank_max** | **int**|  | [optional] 
 **last_checked_from** | **date**|  | [optional] 
 **last_checked_to** | **date**|  | [optional] 
 **link_type** | [**BacklinkLinkTypeFilter**](.md)|  | [optional] 
 **fetch_method** | [**BacklinkFetchMethod**](.md)|  | [optional] 
 **check_interval_seconds** | **int**|  | [optional] 

### Return type

[**BacklinkStatusHistoryResponse**](BacklinkStatusHistoryResponse.md)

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

# **get_backlink_traffic**
> BacklinkTrafficResponse get_backlink_traffic(domain_id, backlink_id, workspace_id)

Get Backlink Traffic

Return organic traffic around each backlink's creation date.

Capped by the controller because each id scans the warehouse once per
connected organic platform, so an uncapped table page could fan out
without bound.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_traffic_response import BacklinkTrafficResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = ['backlink_id_example'] # List[str] | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Backlink Traffic
        api_response = api_instance.get_backlink_traffic(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->get_backlink_traffic:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_backlink_traffic: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | [**List[str]**](str.md)|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkTrafficResponse**](BacklinkTrafficResponse.md)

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

# **get_checks**
> BacklinkChecksResponse get_checks(domain_id, backlink_id, workspace_id, limit=limit, offset=offset)

Get Checks

Return a backlink's check history.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_checks_response import BacklinkChecksResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get Checks
        api_response = api_instance.get_checks(domain_id, backlink_id, workspace_id, limit=limit, offset=offset)
        print("The response of AmICitedBacklinksApi->get_checks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_checks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**BacklinkChecksResponse**](BacklinkChecksResponse.md)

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

# **get_daily_status**
> BacklinkDailyStatusResponse get_daily_status(domain_id, workspace_id, days=days)

Get Daily Status

Return daily backlink status counts for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_daily_status_response import BacklinkDailyStatusResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    days = 30 # int |  (optional) (default to 30)

    try:
        # Get Daily Status
        api_response = api_instance.get_daily_status(domain_id, workspace_id, days=days)
        print("The response of AmICitedBacklinksApi->get_daily_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->get_daily_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **days** | **int**|  | [optional] [default to 30]

### Return type

[**BacklinkDailyStatusResponse**](BacklinkDailyStatusResponse.md)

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

# **list_backlink_ids**
> BacklinkIdsResponse list_backlink_ids(domain_id, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

List Backlink Ids

Return every id matching the table's filters, up to the bulk ceiling.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_change import BacklinkChange
from flowhunt.models.backlink_fetch_method import BacklinkFetchMethod
from flowhunt.models.backlink_ids_response import BacklinkIdsResponse
from flowhunt.models.backlink_link_type_filter import BacklinkLinkTypeFilter
from flowhunt.models.backlink_sort import BacklinkSort
from flowhunt.models.backlink_sort_order import BacklinkSortOrder
from flowhunt.models.backlink_status import BacklinkStatus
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status = flowhunt.BacklinkStatus() # BacklinkStatus | Current status (optional)
    issue = flowhunt.Issue() # Issue | Observed issue or any non-empty issue list (optional)
    enabled = True # bool | Monitoring switched on (optional)
    search = 'search_example' # str | Source, destination or anchor substring (optional)
    added_from = '2013-10-20' # date | Added on or after (optional)
    added_to = '2013-10-20' # date | Added on or before (optional)
    change = flowhunt.BacklinkChange() # BacklinkChange | A status change recorded by a check (optional)
    changed_from = '2013-10-20' # date | Changed on or after (optional)
    changed_to = '2013-10-20' # date | Changed on or before (optional)
    relevancy_min = 3.4 # float |  (optional)
    relevancy_max = 3.4 # float |  (optional)
    domain_rank_min = 56 # int | Source domain rank at least (optional)
    domain_rank_max = 56 # int | Source domain rank at most (optional)
    last_checked_from = '2013-10-20' # date | Checked on or after (optional)
    last_checked_to = '2013-10-20' # date | Checked on or before (optional)
    link_type = flowhunt.BacklinkLinkTypeFilter() # BacklinkLinkTypeFilter | Rel the link was last seen with (optional)
    fetch_method = flowhunt.BacklinkFetchMethod() # BacklinkFetchMethod | How the last check read the source page (optional)
    check_interval_seconds = 56 # int |  (optional)
    sort = flowhunt.BacklinkSort() # BacklinkSort | Ordering (optional)
    sort_order = flowhunt.BacklinkSortOrder() # BacklinkSortOrder | Ordering direction (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Backlink Ids
        api_response = api_instance.list_backlink_ids(domain_id, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedBacklinksApi->list_backlink_ids:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->list_backlink_ids: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **status** | [**BacklinkStatus**](.md)| Current status | [optional] 
 **issue** | [**Issue**](.md)| Observed issue or any non-empty issue list | [optional] 
 **enabled** | **bool**| Monitoring switched on | [optional] 
 **search** | **str**| Source, destination or anchor substring | [optional] 
 **added_from** | **date**| Added on or after | [optional] 
 **added_to** | **date**| Added on or before | [optional] 
 **change** | [**BacklinkChange**](.md)| A status change recorded by a check | [optional] 
 **changed_from** | **date**| Changed on or after | [optional] 
 **changed_to** | **date**| Changed on or before | [optional] 
 **relevancy_min** | **float**|  | [optional] 
 **relevancy_max** | **float**|  | [optional] 
 **domain_rank_min** | **int**| Source domain rank at least | [optional] 
 **domain_rank_max** | **int**| Source domain rank at most | [optional] 
 **last_checked_from** | **date**| Checked on or after | [optional] 
 **last_checked_to** | **date**| Checked on or before | [optional] 
 **link_type** | [**BacklinkLinkTypeFilter**](.md)| Rel the link was last seen with | [optional] 
 **fetch_method** | [**BacklinkFetchMethod**](.md)| How the last check read the source page | [optional] 
 **check_interval_seconds** | **int**|  | [optional] 
 **sort** | [**BacklinkSort**](.md)| Ordering | [optional] 
 **sort_order** | [**BacklinkSortOrder**](.md)| Ordering direction | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**BacklinkIdsResponse**](BacklinkIdsResponse.md)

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

# **list_backlinks**
> BacklinkListResponse list_backlinks(domain_id, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

List Backlinks

Return one filtered page of monitored backlinks for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_change import BacklinkChange
from flowhunt.models.backlink_fetch_method import BacklinkFetchMethod
from flowhunt.models.backlink_link_type_filter import BacklinkLinkTypeFilter
from flowhunt.models.backlink_list_response import BacklinkListResponse
from flowhunt.models.backlink_sort import BacklinkSort
from flowhunt.models.backlink_sort_order import BacklinkSortOrder
from flowhunt.models.backlink_status import BacklinkStatus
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    status = flowhunt.BacklinkStatus() # BacklinkStatus | Current status (optional)
    issue = flowhunt.Issue() # Issue | Observed issue or any non-empty issue list (optional)
    enabled = True # bool | Monitoring switched on (optional)
    search = 'search_example' # str | Source, destination or anchor substring (optional)
    added_from = '2013-10-20' # date | Added on or after (optional)
    added_to = '2013-10-20' # date | Added on or before (optional)
    change = flowhunt.BacklinkChange() # BacklinkChange | A status change recorded by a check (optional)
    changed_from = '2013-10-20' # date | Changed on or after (optional)
    changed_to = '2013-10-20' # date | Changed on or before (optional)
    relevancy_min = 3.4 # float |  (optional)
    relevancy_max = 3.4 # float |  (optional)
    domain_rank_min = 56 # int | Source domain rank at least (optional)
    domain_rank_max = 56 # int | Source domain rank at most (optional)
    last_checked_from = '2013-10-20' # date | Checked on or after (optional)
    last_checked_to = '2013-10-20' # date | Checked on or before (optional)
    link_type = flowhunt.BacklinkLinkTypeFilter() # BacklinkLinkTypeFilter | Rel the link was last seen with (optional)
    fetch_method = flowhunt.BacklinkFetchMethod() # BacklinkFetchMethod | How the last check read the source page (optional)
    check_interval_seconds = 56 # int |  (optional)
    sort = flowhunt.BacklinkSort() # BacklinkSort | Ordering (optional)
    sort_order = flowhunt.BacklinkSortOrder() # BacklinkSortOrder | Ordering direction (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Backlinks
        api_response = api_instance.list_backlinks(domain_id, workspace_id, status=status, issue=issue, enabled=enabled, search=search, added_from=added_from, added_to=added_to, change=change, changed_from=changed_from, changed_to=changed_to, relevancy_min=relevancy_min, relevancy_max=relevancy_max, domain_rank_min=domain_rank_min, domain_rank_max=domain_rank_max, last_checked_from=last_checked_from, last_checked_to=last_checked_to, link_type=link_type, fetch_method=fetch_method, check_interval_seconds=check_interval_seconds, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedBacklinksApi->list_backlinks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->list_backlinks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **status** | [**BacklinkStatus**](.md)| Current status | [optional] 
 **issue** | [**Issue**](.md)| Observed issue or any non-empty issue list | [optional] 
 **enabled** | **bool**| Monitoring switched on | [optional] 
 **search** | **str**| Source, destination or anchor substring | [optional] 
 **added_from** | **date**| Added on or after | [optional] 
 **added_to** | **date**| Added on or before | [optional] 
 **change** | [**BacklinkChange**](.md)| A status change recorded by a check | [optional] 
 **changed_from** | **date**| Changed on or after | [optional] 
 **changed_to** | **date**| Changed on or before | [optional] 
 **relevancy_min** | **float**|  | [optional] 
 **relevancy_max** | **float**|  | [optional] 
 **domain_rank_min** | **int**| Source domain rank at least | [optional] 
 **domain_rank_max** | **int**| Source domain rank at most | [optional] 
 **last_checked_from** | **date**| Checked on or after | [optional] 
 **last_checked_to** | **date**| Checked on or before | [optional] 
 **link_type** | [**BacklinkLinkTypeFilter**](.md)| Rel the link was last seen with | [optional] 
 **fetch_method** | [**BacklinkFetchMethod**](.md)| How the last check read the source page | [optional] 
 **check_interval_seconds** | **int**|  | [optional] 
 **sort** | [**BacklinkSort**](.md)| Ordering | [optional] 
 **sort_order** | [**BacklinkSortOrder**](.md)| Ordering direction | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**BacklinkListResponse**](BacklinkListResponse.md)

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

# **pause_backlink**
> BacklinkSchema pause_backlink(domain_id, backlink_id, workspace_id)

Pause Backlink

Pause backlink monitoring.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_schema import BacklinkSchema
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Pause Backlink
        api_response = api_instance.pause_backlink(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->pause_backlink:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->pause_backlink: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkSchema**](BacklinkSchema.md)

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

# **refresh_backlink_source_metrics**
> BacklinkSourceMetricsRefreshResponse refresh_backlink_source_metrics(domain_id, backlink_id, workspace_id, force=force)

Refresh Backlink Source Metrics

Queue an asynchronous DataForSEO source URL refresh.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_source_metrics_refresh_response import BacklinkSourceMetricsRefreshResponse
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    force = False # bool |  (optional) (default to False)

    try:
        # Refresh Backlink Source Metrics
        api_response = api_instance.refresh_backlink_source_metrics(domain_id, backlink_id, workspace_id, force=force)
        print("The response of AmICitedBacklinksApi->refresh_backlink_source_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->refresh_backlink_source_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **force** | **bool**|  | [optional] [default to False]

### Return type

[**BacklinkSourceMetricsRefreshResponse**](BacklinkSourceMetricsRefreshResponse.md)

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

# **request_check**
> BacklinkSchema request_check(domain_id, backlink_id, workspace_id)

Request Check

Schedule an immediate backlink check.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_schema import BacklinkSchema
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Request Check
        api_response = api_instance.request_check(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->request_check:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->request_check: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkSchema**](BacklinkSchema.md)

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

# **resume_backlink**
> BacklinkSchema resume_backlink(domain_id, backlink_id, workspace_id)

Resume Backlink

Resume backlink monitoring.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_schema import BacklinkSchema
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Resume Backlink
        api_response = api_instance.resume_backlink(domain_id, backlink_id, workspace_id)
        print("The response of AmICitedBacklinksApi->resume_backlink:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->resume_backlink: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BacklinkSchema**](BacklinkSchema.md)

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

# **update_backlink**
> BacklinkSchema update_backlink(domain_id, backlink_id, workspace_id, backlink_update_request)

Update Backlink

Update a backlink monitor's mutable settings.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.backlink_schema import BacklinkSchema
from flowhunt.models.backlink_update_request import BacklinkUpdateRequest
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
    api_instance = flowhunt.AmICitedBacklinksApi(api_client)
    domain_id = 'domain_id_example' # str | 
    backlink_id = 'backlink_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    backlink_update_request = flowhunt.BacklinkUpdateRequest() # BacklinkUpdateRequest | 

    try:
        # Update Backlink
        api_response = api_instance.update_backlink(domain_id, backlink_id, workspace_id, backlink_update_request)
        print("The response of AmICitedBacklinksApi->update_backlink:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBacklinksApi->update_backlink: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **backlink_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **backlink_update_request** | [**BacklinkUpdateRequest**](BacklinkUpdateRequest.md)|  | 

### Return type

[**BacklinkSchema**](BacklinkSchema.md)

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

