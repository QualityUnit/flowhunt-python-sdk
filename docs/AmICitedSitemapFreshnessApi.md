# flowhunt.AmICitedSitemapFreshnessApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_freshness_changes**](AmICitedSitemapFreshnessApi.md#get_freshness_changes) | **GET** /v2/amicited/domains/{domain_id}/freshness/changes | Get Freshness Changes
[**get_freshness_directories**](AmICitedSitemapFreshnessApi.md#get_freshness_directories) | **GET** /v2/amicited/domains/{domain_id}/freshness/directories | Get Freshness Directories
[**get_freshness_hosts**](AmICitedSitemapFreshnessApi.md#get_freshness_hosts) | **GET** /v2/amicited/domains/{domain_id}/freshness/hosts | Get Freshness Hosts
[**get_freshness_organic_position_impact**](AmICitedSitemapFreshnessApi.md#get_freshness_organic_position_impact) | **GET** /v2/amicited/domains/{domain_id}/freshness/organic-position-impact | Get Freshness Organic Position Impact
[**get_freshness_position_impact**](AmICitedSitemapFreshnessApi.md#get_freshness_position_impact) | **GET** /v2/amicited/domains/{domain_id}/freshness/position-impact | Get Freshness Position Impact
[**get_freshness_timeline**](AmICitedSitemapFreshnessApi.md#get_freshness_timeline) | **GET** /v2/amicited/domains/{domain_id}/freshness/timeline | Get Freshness Timeline
[**recheck_freshness_host**](AmICitedSitemapFreshnessApi.md#recheck_freshness_host) | **POST** /v2/amicited/domains/{domain_id}/freshness/recheck | Recheck Freshness Host


# **get_freshness_changes**
> FreshnessChangesResponse get_freshness_changes(domain_id, workspace_id, host, day, event=event, limit=limit, offset=offset)

Get Freshness Changes

Return the URLs one host added or removed on one day.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_changes_response import FreshnessChangesResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    host = 'host_example' # str | Host to drill into (must be in scope)
    day = '2013-10-20' # date | Calendar day (UTC) to drill into
    event = 'event_example' # str |  (optional)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get Freshness Changes
        api_response = api_instance.get_freshness_changes(domain_id, workspace_id, host, day, event=event, limit=limit, offset=offset)
        print("The response of AmICitedSitemapFreshnessApi->get_freshness_changes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->get_freshness_changes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **host** | **str**| Host to drill into (must be in scope) | 
 **day** | **date**| Calendar day (UTC) to drill into | 
 **event** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**FreshnessChangesResponse**](FreshnessChangesResponse.md)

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

# **get_freshness_directories**
> FreshnessDirectoriesResponse get_freshness_directories(domain_id, workspace_id, depth=depth, path=path)

Get Freshness Directories

Return every scoped host's subdirectory breakdown at ``depth``.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_directories_response import FreshnessDirectoriesResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    depth = 56 # int | Single path depth; omit for the whole tree (treemap) (optional)
    path = 'path_example' # str | Narrow to one directory prefix (optional)

    try:
        # Get Freshness Directories
        api_response = api_instance.get_freshness_directories(domain_id, workspace_id, depth=depth, path=path)
        print("The response of AmICitedSitemapFreshnessApi->get_freshness_directories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->get_freshness_directories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **depth** | **int**| Single path depth; omit for the whole tree (treemap) | [optional] 
 **path** | **str**| Narrow to one directory prefix | [optional] 

### Return type

[**FreshnessDirectoriesResponse**](FreshnessDirectoriesResponse.md)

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

# **get_freshness_hosts**
> FreshnessHostsResponse get_freshness_hosts(domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)

Get Freshness Hosts

Return the freshness-index leaderboard with our domain pinned first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_hosts_response import FreshnessHostsResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    days = 30 # int | Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given (optional) (default to 30)
    start_date = '2013-10-20' # date | First day (UTC) of a custom range; needs end_date (optional)
    end_date = '2013-10-20' # date | Last day (UTC) of a custom range of at most 3660 days; overrides days (optional)

    try:
        # Get Freshness Hosts
        api_response = api_instance.get_freshness_hosts(domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedSitemapFreshnessApi->get_freshness_hosts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->get_freshness_hosts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **days** | **int**| Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given | [optional] [default to 30]
 **start_date** | **date**| First day (UTC) of a custom range; needs end_date | [optional] 
 **end_date** | **date**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] 

### Return type

[**FreshnessHostsResponse**](FreshnessHostsResponse.md)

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

# **get_freshness_organic_position_impact**
> FreshnessOrganicPositionImpactResponse get_freshness_organic_position_impact(domain_id, workspace_id)

Get Freshness Organic Position Impact

Page age vs organic search rank for the domain's own top pages.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_organic_position_impact_response import FreshnessOrganicPositionImpactResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Freshness Organic Position Impact
        api_response = api_instance.get_freshness_organic_position_impact(domain_id, workspace_id)
        print("The response of AmICitedSitemapFreshnessApi->get_freshness_organic_position_impact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->get_freshness_organic_position_impact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**FreshnessOrganicPositionImpactResponse**](FreshnessOrganicPositionImpactResponse.md)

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

# **get_freshness_position_impact**
> FreshnessPositionImpactResponse get_freshness_position_impact(domain_id, workspace_id)

Get Freshness Position Impact

Page age vs citation rank for every URL cited under this domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_position_impact_response import FreshnessPositionImpactResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Freshness Position Impact
        api_response = api_instance.get_freshness_position_impact(domain_id, workspace_id)
        print("The response of AmICitedSitemapFreshnessApi->get_freshness_position_impact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->get_freshness_position_impact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**FreshnessPositionImpactResponse**](FreshnessPositionImpactResponse.md)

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

# **get_freshness_timeline**
> FreshnessTimelineResponse get_freshness_timeline(domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)

Get Freshness Timeline

Return the day-by-day sitemap churn for the domain and its competitors.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_timeline_response import FreshnessTimelineResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    days = 30 # int | Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given (optional) (default to 30)
    start_date = '2013-10-20' # date | First day (UTC) of a custom range; needs end_date (optional)
    end_date = '2013-10-20' # date | Last day (UTC) of a custom range of at most 3660 days; overrides days (optional)

    try:
        # Get Freshness Timeline
        api_response = api_instance.get_freshness_timeline(domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedSitemapFreshnessApi->get_freshness_timeline:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->get_freshness_timeline: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **days** | **int**| Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given | [optional] [default to 30]
 **start_date** | **date**| First day (UTC) of a custom range; needs end_date | [optional] 
 **end_date** | **date**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] 

### Return type

[**FreshnessTimelineResponse**](FreshnessTimelineResponse.md)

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

# **recheck_freshness_host**
> FreshnessRecheckResponse recheck_freshness_host(domain_id, workspace_id, host)

Recheck Freshness Host

Charge a credit and enqueue an immediate re-crawl of one host.

Returns ``409`` **without charging** when the host already ran inside its
23-hour window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.freshness_recheck_response import FreshnessRecheckResponse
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
    api_instance = flowhunt.AmICitedSitemapFreshnessApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    host = 'host_example' # str | Host to re-crawl now (must be in scope)

    try:
        # Recheck Freshness Host
        api_response = api_instance.recheck_freshness_host(domain_id, workspace_id, host)
        print("The response of AmICitedSitemapFreshnessApi->recheck_freshness_host:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSitemapFreshnessApi->recheck_freshness_host: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **host** | **str**| Host to re-crawl now (must be in scope) | 

### Return type

[**FreshnessRecheckResponse**](FreshnessRecheckResponse.md)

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

