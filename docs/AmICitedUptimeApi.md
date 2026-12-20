# flowhunt.AmICitedUptimeApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**acknowledge_heartbeat_incident**](AmICitedUptimeApi.md#acknowledge_heartbeat_incident) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id}/acknowledge | Acknowledge Heartbeat Incident
[**acknowledge_uptime_incident**](AmICitedUptimeApi.md#acknowledge_uptime_incident) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id}/acknowledge | Acknowledge Uptime Incident
[**create_heartbeat_monitor**](AmICitedUptimeApi.md#create_heartbeat_monitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats | Create Heartbeat Monitor
[**create_maintenance_window**](AmICitedUptimeApi.md#create_maintenance_window) | **POST** /v2/amicited/uptime/maintenance-windows | Create Maintenance Window
[**create_uptime_monitor**](AmICitedUptimeApi.md#create_uptime_monitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors | Create Uptime Monitor
[**delete_heartbeat_monitor**](AmICitedUptimeApi.md#delete_heartbeat_monitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Delete Heartbeat Monitor
[**delete_maintenance_window**](AmICitedUptimeApi.md#delete_maintenance_window) | **DELETE** /v2/amicited/uptime/maintenance-windows/{window_id} | Delete Maintenance Window
[**delete_uptime_monitor**](AmICitedUptimeApi.md#delete_uptime_monitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Delete Uptime Monitor
[**enable_heartbeat_badge**](AmICitedUptimeApi.md#enable_heartbeat_badge) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Enable Heartbeat Badge
[**enable_uptime_badge**](AmICitedUptimeApi.md#enable_uptime_badge) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Enable Uptime Badge
[**get_domain_uptime_incidents**](AmICitedUptimeApi.md#get_domain_uptime_incidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/incidents | Get Domain Uptime Incidents
[**get_heartbeat_daily**](AmICitedUptimeApi.md#get_heartbeat_daily) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/daily | Get Heartbeat Daily
[**get_heartbeat_incidents**](AmICitedUptimeApi.md#get_heartbeat_incidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents | Get Heartbeat Incidents
[**get_heartbeat_intraday**](AmICitedUptimeApi.md#get_heartbeat_intraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/intraday | Get Heartbeat Intraday
[**get_heartbeat_monitor**](AmICitedUptimeApi.md#get_heartbeat_monitor) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Get Heartbeat Monitor
[**get_public_uptime_badge**](AmICitedUptimeApi.md#get_public_uptime_badge) | **GET** /v2/public/amicited/uptime/badge/{badge_token}.svg | Get Public Uptime Badge
[**get_public_uptime_chart24h**](AmICitedUptimeApi.md#get_public_uptime_chart24h) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-24h.svg | Get Public Uptime Chart 24H
[**get_public_uptime_chart90d**](AmICitedUptimeApi.md#get_public_uptime_chart90d) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-90d.svg | Get Public Uptime Chart 90D
[**get_uptime_check_counts**](AmICitedUptimeApi.md#get_uptime_check_counts) | **GET** /v2/amicited/domains/{domain_id}/uptime/check-counts | Get Uptime Check Counts
[**get_uptime_daily**](AmICitedUptimeApi.md#get_uptime_daily) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/daily | Get Uptime Daily
[**get_uptime_incidents**](AmICitedUptimeApi.md#get_uptime_incidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents | Get Uptime Incidents
[**get_uptime_intraday**](AmICitedUptimeApi.md#get_uptime_intraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/intraday | Get Uptime Intraday
[**get_uptime_recent_checks**](AmICitedUptimeApi.md#get_uptime_recent_checks) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/checks | Get Uptime Recent Checks
[**get_uptime_sla_report**](AmICitedUptimeApi.md#get_uptime_sla_report) | **GET** /v2/amicited/uptime/sla-report | Get Uptime Sla Report
[**get_uptime_summary**](AmICitedUptimeApi.md#get_uptime_summary) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/summary | Get Uptime Summary
[**get_uptime_technical_health**](AmICitedUptimeApi.md#get_uptime_technical_health) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/health | Get Uptime Technical Health
[**get_uptime_timeseries**](AmICitedUptimeApi.md#get_uptime_timeseries) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/timeseries | Get Uptime Timeseries
[**heartbeat_badge_chart24h**](AmICitedUptimeApi.md#heartbeat_badge_chart24h) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-24h.svg | Heartbeat Badge Chart 24H
[**heartbeat_badge_chart90d**](AmICitedUptimeApi.md#heartbeat_badge_chart90d) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-90d.svg | Heartbeat Badge Chart 90D
[**heartbeat_badge_widget**](AmICitedUptimeApi.md#heartbeat_badge_widget) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/widget.svg | Heartbeat Badge Widget
[**heartbeat_chart24h**](AmICitedUptimeApi.md#heartbeat_chart24h) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-24h.svg | Heartbeat Chart 24H
[**heartbeat_chart90d**](AmICitedUptimeApi.md#heartbeat_chart90d) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-90d.svg | Heartbeat Chart 90D
[**heartbeat_pixel**](AmICitedUptimeApi.md#heartbeat_pixel) | **GET** /v2/amicited/heartbeat/{ping_token}/pixel.gif | Heartbeat Pixel
[**heartbeat_widget**](AmICitedUptimeApi.md#heartbeat_widget) | **GET** /v2/amicited/heartbeat/{ping_token}/widget.svg | Heartbeat Widget
[**list_heartbeat_monitors**](AmICitedUptimeApi.md#list_heartbeat_monitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats | List Heartbeat Monitors
[**list_maintenance_windows**](AmICitedUptimeApi.md#list_maintenance_windows) | **GET** /v2/amicited/uptime/maintenance-windows | List Maintenance Windows
[**list_uptime_monitors**](AmICitedUptimeApi.md#list_uptime_monitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors | List Uptime Monitors
[**pause_uptime_monitor**](AmICitedUptimeApi.md#pause_uptime_monitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/pause | Pause Uptime Monitor
[**ping_heartbeat_get**](AmICitedUptimeApi.md#ping_heartbeat_get) | **GET** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Get
[**ping_heartbeat_post**](AmICitedUptimeApi.md#ping_heartbeat_post) | **POST** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Post
[**reset_heartbeat_token**](AmICitedUptimeApi.md#reset_heartbeat_token) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/reset-token | Reset Heartbeat Token
[**resume_uptime_monitor**](AmICitedUptimeApi.md#resume_uptime_monitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/resume | Resume Uptime Monitor
[**revoke_heartbeat_badge**](AmICitedUptimeApi.md#revoke_heartbeat_badge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Revoke Heartbeat Badge
[**revoke_uptime_badge**](AmICitedUptimeApi.md#revoke_uptime_badge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Revoke Uptime Badge
[**set_heartbeat_incident_comment**](AmICitedUptimeApi.md#set_heartbeat_incident_comment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id} | Set Heartbeat Incident Comment
[**set_uptime_incident_comment**](AmICitedUptimeApi.md#set_uptime_incident_comment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id} | Set Uptime Incident Comment
[**test_uptime_alert_channel**](AmICitedUptimeApi.md#test_uptime_alert_channel) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/alert-channels/test | Test Uptime Alert Channel
[**unsubscribe_uptime_alerts**](AmICitedUptimeApi.md#unsubscribe_uptime_alerts) | **GET** /v2/amicited/uptime/unsubscribe | Unsubscribe Uptime Alerts
[**update_heartbeat_monitor**](AmICitedUptimeApi.md#update_heartbeat_monitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Update Heartbeat Monitor
[**update_maintenance_window**](AmICitedUptimeApi.md#update_maintenance_window) | **PATCH** /v2/amicited/uptime/maintenance-windows/{window_id} | Update Maintenance Window
[**update_uptime_monitor**](AmICitedUptimeApi.md#update_uptime_monitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Update Uptime Monitor


# **acknowledge_heartbeat_incident**
> Completed acknowledge_heartbeat_incident(domain_id, heartbeat_id, incident_id, workspace_id)

Acknowledge Heartbeat Incident

Acknowledge a heartbeat incident so repeat alerts stop.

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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    incident_id = 'incident_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Acknowledge Heartbeat Incident
        api_response = api_instance.acknowledge_heartbeat_incident(domain_id, heartbeat_id, incident_id, workspace_id)
        print("The response of AmICitedUptimeApi->acknowledge_heartbeat_incident:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->acknowledge_heartbeat_incident: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **incident_id** | **str**|  | 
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

# **acknowledge_uptime_incident**
> Completed acknowledge_uptime_incident(domain_id, monitor_id, incident_id, workspace_id)

Acknowledge Uptime Incident

Acknowledge an incident so repeat alerts stop.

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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    incident_id = 'incident_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Acknowledge Uptime Incident
        api_response = api_instance.acknowledge_uptime_incident(domain_id, monitor_id, incident_id, workspace_id)
        print("The response of AmICitedUptimeApi->acknowledge_uptime_incident:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->acknowledge_uptime_incident: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **incident_id** | **str**|  | 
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

# **create_heartbeat_monitor**
> UptimeHeartbeatSchema create_heartbeat_monitor(domain_id, workspace_id, uptime_heartbeat_create_request)

Create Heartbeat Monitor

Create a heartbeat monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_create_request import UptimeHeartbeatCreateRequest
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_heartbeat_create_request = flowhunt.UptimeHeartbeatCreateRequest() # UptimeHeartbeatCreateRequest | 

    try:
        # Create Heartbeat Monitor
        api_response = api_instance.create_heartbeat_monitor(domain_id, workspace_id, uptime_heartbeat_create_request)
        print("The response of AmICitedUptimeApi->create_heartbeat_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->create_heartbeat_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_heartbeat_create_request** | [**UptimeHeartbeatCreateRequest**](UptimeHeartbeatCreateRequest.md)|  | 

### Return type

[**UptimeHeartbeatSchema**](UptimeHeartbeatSchema.md)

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

# **create_maintenance_window**
> UptimeMaintenanceWindowSchema create_maintenance_window(workspace_id, uptime_maintenance_window_create_request)

Create Maintenance Window

Create an uptime maintenance window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_maintenance_window_create_request import UptimeMaintenanceWindowCreateRequest
from flowhunt.models.uptime_maintenance_window_schema import UptimeMaintenanceWindowSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_maintenance_window_create_request = flowhunt.UptimeMaintenanceWindowCreateRequest() # UptimeMaintenanceWindowCreateRequest | 

    try:
        # Create Maintenance Window
        api_response = api_instance.create_maintenance_window(workspace_id, uptime_maintenance_window_create_request)
        print("The response of AmICitedUptimeApi->create_maintenance_window:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->create_maintenance_window: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **uptime_maintenance_window_create_request** | [**UptimeMaintenanceWindowCreateRequest**](UptimeMaintenanceWindowCreateRequest.md)|  | 

### Return type

[**UptimeMaintenanceWindowSchema**](UptimeMaintenanceWindowSchema.md)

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

# **create_uptime_monitor**
> UptimeMonitorSchema create_uptime_monitor(domain_id, workspace_id, uptime_monitor_create_request)

Create Uptime Monitor

Create a homepage or arbitrary-URL monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_monitor_create_request import UptimeMonitorCreateRequest
from flowhunt.models.uptime_monitor_schema import UptimeMonitorSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_monitor_create_request = flowhunt.UptimeMonitorCreateRequest() # UptimeMonitorCreateRequest | 

    try:
        # Create Uptime Monitor
        api_response = api_instance.create_uptime_monitor(domain_id, workspace_id, uptime_monitor_create_request)
        print("The response of AmICitedUptimeApi->create_uptime_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->create_uptime_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_monitor_create_request** | [**UptimeMonitorCreateRequest**](UptimeMonitorCreateRequest.md)|  | 

### Return type

[**UptimeMonitorSchema**](UptimeMonitorSchema.md)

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

# **delete_heartbeat_monitor**
> Completed delete_heartbeat_monitor(domain_id, heartbeat_id, workspace_id)

Delete Heartbeat Monitor

Delete a heartbeat monitor.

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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Heartbeat Monitor
        api_response = api_instance.delete_heartbeat_monitor(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->delete_heartbeat_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->delete_heartbeat_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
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

# **delete_maintenance_window**
> Completed delete_maintenance_window(window_id, workspace_id)

Delete Maintenance Window

Delete an uptime maintenance window.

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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    window_id = 'window_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Maintenance Window
        api_response = api_instance.delete_maintenance_window(window_id, workspace_id)
        print("The response of AmICitedUptimeApi->delete_maintenance_window:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->delete_maintenance_window: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **window_id** | **str**|  | 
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

# **delete_uptime_monitor**
> Completed delete_uptime_monitor(domain_id, monitor_id, workspace_id)

Delete Uptime Monitor

Delete a monitor row.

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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Uptime Monitor
        api_response = api_instance.delete_uptime_monitor(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->delete_uptime_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->delete_uptime_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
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

# **enable_heartbeat_badge**
> UptimeHeartbeatSchema enable_heartbeat_badge(domain_id, heartbeat_id, workspace_id)

Enable Heartbeat Badge

Enable the read-only public badge token for a heartbeat monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Enable Heartbeat Badge
        api_response = api_instance.enable_heartbeat_badge(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->enable_heartbeat_badge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->enable_heartbeat_badge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeHeartbeatSchema**](UptimeHeartbeatSchema.md)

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

# **enable_uptime_badge**
> UptimeBadgeResponse enable_uptime_badge(domain_id, monitor_id, workspace_id)

Enable Uptime Badge

Enable and return the public uptime badge URL for a monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_badge_response import UptimeBadgeResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Enable Uptime Badge
        api_response = api_instance.enable_uptime_badge(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->enable_uptime_badge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->enable_uptime_badge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeBadgeResponse**](UptimeBadgeResponse.md)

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

# **get_domain_uptime_incidents**
> UptimeIncidentsResponse get_domain_uptime_incidents(domain_id, workspace_id, limit=limit, before_started_at=before_started_at, before_incident_id=before_incident_id)

Get Domain Uptime Incidents

Every incident across the domain's monitors, most recent first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_incidents_response import UptimeIncidentsResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 50 # int |  (optional) (default to 50)
    before_started_at = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    before_incident_id = 'before_incident_id_example' # str |  (optional)

    try:
        # Get Domain Uptime Incidents
        api_response = api_instance.get_domain_uptime_incidents(domain_id, workspace_id, limit=limit, before_started_at=before_started_at, before_incident_id=before_incident_id)
        print("The response of AmICitedUptimeApi->get_domain_uptime_incidents:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_domain_uptime_incidents: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 50]
 **before_started_at** | **datetime**|  | [optional] 
 **before_incident_id** | **str**|  | [optional] 

### Return type

[**UptimeIncidentsResponse**](UptimeIncidentsResponse.md)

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

# **get_heartbeat_daily**
> UptimeDailyStatusResponse get_heartbeat_daily(domain_id, heartbeat_id, workspace_id)

Get Heartbeat Daily

The 90-day heartbeat availability bar.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_daily_status_response import UptimeDailyStatusResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Heartbeat Daily
        api_response = api_instance.get_heartbeat_daily(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_heartbeat_daily:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_heartbeat_daily: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeDailyStatusResponse**](UptimeDailyStatusResponse.md)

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

# **get_heartbeat_incidents**
> UptimeIncidentsResponse get_heartbeat_incidents(domain_id, heartbeat_id, workspace_id, limit=limit, before_started_at=before_started_at, before_incident_id=before_incident_id)

Get Heartbeat Incidents

Return a heartbeat monitor's incident timeline.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_incidents_response import UptimeIncidentsResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 50 # int |  (optional) (default to 50)
    before_started_at = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    before_incident_id = 'before_incident_id_example' # str |  (optional)

    try:
        # Get Heartbeat Incidents
        api_response = api_instance.get_heartbeat_incidents(domain_id, heartbeat_id, workspace_id, limit=limit, before_started_at=before_started_at, before_incident_id=before_incident_id)
        print("The response of AmICitedUptimeApi->get_heartbeat_incidents:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_heartbeat_incidents: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 50]
 **before_started_at** | **datetime**|  | [optional] 
 **before_incident_id** | **str**|  | [optional] 

### Return type

[**UptimeIncidentsResponse**](UptimeIncidentsResponse.md)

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

# **get_heartbeat_intraday**
> UptimeIntradayStatusResponse get_heartbeat_intraday(domain_id, heartbeat_id, workspace_id)

Get Heartbeat Intraday

The 24h heartbeat availability bar (15-minute cells).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_intraday_status_response import UptimeIntradayStatusResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Heartbeat Intraday
        api_response = api_instance.get_heartbeat_intraday(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_heartbeat_intraday:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_heartbeat_intraday: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeIntradayStatusResponse**](UptimeIntradayStatusResponse.md)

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

# **get_heartbeat_monitor**
> UptimeHeartbeatSchema get_heartbeat_monitor(domain_id, heartbeat_id, workspace_id)

Get Heartbeat Monitor

Return one heartbeat monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Heartbeat Monitor
        api_response = api_instance.get_heartbeat_monitor(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_heartbeat_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_heartbeat_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeHeartbeatSchema**](UptimeHeartbeatSchema.md)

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

# **get_public_uptime_badge**
> get_public_uptime_badge(badge_token)

Get Public Uptime Badge

Return a public SVG uptime badge for an opaque monitor token.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    badge_token = 'badge_token_example' # str | 

    try:
        # Get Public Uptime Badge
        api_instance.get_public_uptime_badge(badge_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_public_uptime_badge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **badge_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_public_uptime_chart24h**
> get_public_uptime_chart24h(badge_token)

Get Public Uptime Chart 24H

Return a public 24h availability bar SVG for an opaque monitor token.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    badge_token = 'badge_token_example' # str | 

    try:
        # Get Public Uptime Chart 24H
        api_instance.get_public_uptime_chart24h(badge_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_public_uptime_chart24h: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **badge_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_public_uptime_chart90d**
> get_public_uptime_chart90d(badge_token)

Get Public Uptime Chart 90D

Return a public 90-day availability bar SVG for an opaque monitor token.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    badge_token = 'badge_token_example' # str | 

    try:
        # Get Public Uptime Chart 90D
        api_instance.get_public_uptime_chart90d(badge_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_public_uptime_chart90d: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **badge_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_uptime_check_counts**
> UptimeCheckCountsResponse get_uptime_check_counts(domain_id, workspace_id)

Get Uptime Check Counts

Per-monitor check counts over the last 24h for the domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_check_counts_response import UptimeCheckCountsResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Uptime Check Counts
        api_response = api_instance.get_uptime_check_counts(domain_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_uptime_check_counts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_check_counts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeCheckCountsResponse**](UptimeCheckCountsResponse.md)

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

# **get_uptime_daily**
> UptimeDailyStatusResponse get_uptime_daily(domain_id, monitor_id, workspace_id)

Get Uptime Daily

The 90-day availability bar.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_daily_status_response import UptimeDailyStatusResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Uptime Daily
        api_response = api_instance.get_uptime_daily(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_uptime_daily:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_daily: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeDailyStatusResponse**](UptimeDailyStatusResponse.md)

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

# **get_uptime_incidents**
> UptimeIncidentsResponse get_uptime_incidents(domain_id, monitor_id, workspace_id, limit=limit, before_started_at=before_started_at, before_incident_id=before_incident_id)

Get Uptime Incidents

A monitor's incident timeline, most recent first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_incidents_response import UptimeIncidentsResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 50 # int |  (optional) (default to 50)
    before_started_at = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    before_incident_id = 'before_incident_id_example' # str |  (optional)

    try:
        # Get Uptime Incidents
        api_response = api_instance.get_uptime_incidents(domain_id, monitor_id, workspace_id, limit=limit, before_started_at=before_started_at, before_incident_id=before_incident_id)
        print("The response of AmICitedUptimeApi->get_uptime_incidents:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_incidents: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 50]
 **before_started_at** | **datetime**|  | [optional] 
 **before_incident_id** | **str**|  | [optional] 

### Return type

[**UptimeIncidentsResponse**](UptimeIncidentsResponse.md)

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

# **get_uptime_intraday**
> UptimeIntradayStatusResponse get_uptime_intraday(domain_id, monitor_id, workspace_id)

Get Uptime Intraday

The 24h availability bar (15-minute cells).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_intraday_status_response import UptimeIntradayStatusResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Uptime Intraday
        api_response = api_instance.get_uptime_intraday(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_uptime_intraday:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_intraday: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeIntradayStatusResponse**](UptimeIntradayStatusResponse.md)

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

# **get_uptime_recent_checks**
> RecentChecksResponse get_uptime_recent_checks(domain_id, monitor_id, workspace_id, limit=limit, offset=offset, status=status, min_response_bytes=min_response_bytes, since=since, until=until)

Get Uptime Recent Checks

A filtered, paginated page of individual checks, newest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.recent_checks_response import RecentChecksResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)
    status = 'status_example' # str | up / degraded / down / blocked (optional)
    min_response_bytes = 56 # int |  (optional)
    since = '2013-10-20T19:20:30+01:00' # datetime | ISO lower bound (optional)
    until = '2013-10-20T19:20:30+01:00' # datetime | ISO upper bound (optional)

    try:
        # Get Uptime Recent Checks
        api_response = api_instance.get_uptime_recent_checks(domain_id, monitor_id, workspace_id, limit=limit, offset=offset, status=status, min_response_bytes=min_response_bytes, since=since, until=until)
        print("The response of AmICitedUptimeApi->get_uptime_recent_checks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_recent_checks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]
 **status** | **str**| up / degraded / down / blocked | [optional] 
 **min_response_bytes** | **int**|  | [optional] 
 **since** | **datetime**| ISO lower bound | [optional] 
 **until** | **datetime**| ISO upper bound | [optional] 

### Return type

[**RecentChecksResponse**](RecentChecksResponse.md)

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

# **get_uptime_sla_report**
> UptimeSlaReportResponse get_uptime_sla_report(domain_id, month, workspace_id)

Get Uptime Sla Report

Return a monthly SLA report for every monitor in a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_sla_report_response import UptimeSlaReportResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    month = 'month_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Uptime Sla Report
        api_response = api_instance.get_uptime_sla_report(domain_id, month, workspace_id)
        print("The response of AmICitedUptimeApi->get_uptime_sla_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_sla_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **month** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeSlaReportResponse**](UptimeSlaReportResponse.md)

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

# **get_uptime_summary**
> UptimeSummariesResponse get_uptime_summary(domain_id, monitor_id, workspace_id)

Get Uptime Summary

Uptime summaries for the standard windows (24h / 7d / 30d / 90d).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_summaries_response import UptimeSummariesResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Uptime Summary
        api_response = api_instance.get_uptime_summary(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_uptime_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeSummariesResponse**](UptimeSummariesResponse.md)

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

# **get_uptime_technical_health**
> TechnicalHealthResponse get_uptime_technical_health(domain_id, monitor_id, workspace_id)

Get Uptime Technical Health

The monitor's latest SSL / DNS / domain-registration snapshot.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.technical_health_response import TechnicalHealthResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Uptime Technical Health
        api_response = api_instance.get_uptime_technical_health(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->get_uptime_technical_health:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_technical_health: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**TechnicalHealthResponse**](TechnicalHealthResponse.md)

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

# **get_uptime_timeseries**
> UptimeTimeseriesResponse get_uptime_timeseries(domain_id, monitor_id, workspace_id, days=days)

Get Uptime Timeseries

Availability + response-time chart series over the window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_timeseries_response import UptimeTimeseriesResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    days = 7 # int | Look-back window in days (optional) (default to 7)

    try:
        # Get Uptime Timeseries
        api_response = api_instance.get_uptime_timeseries(domain_id, monitor_id, workspace_id, days=days)
        print("The response of AmICitedUptimeApi->get_uptime_timeseries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->get_uptime_timeseries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **days** | **int**| Look-back window in days | [optional] [default to 7]

### Return type

[**UptimeTimeseriesResponse**](UptimeTimeseriesResponse.md)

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

# **heartbeat_badge_chart24h**
> heartbeat_badge_chart24h(badge_token)

Heartbeat Badge Chart 24H

Return a cacheable 24h availability bar SVG resolved by the badge token.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    badge_token = 'badge_token_example' # str | 

    try:
        # Heartbeat Badge Chart 24H
        api_instance.heartbeat_badge_chart24h(badge_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_badge_chart24h: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **badge_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeat_badge_chart90d**
> heartbeat_badge_chart90d(badge_token)

Heartbeat Badge Chart 90D

Return a cacheable 90-day availability bar SVG resolved by the badge token.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    badge_token = 'badge_token_example' # str | 

    try:
        # Heartbeat Badge Chart 90D
        api_instance.heartbeat_badge_chart90d(badge_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_badge_chart90d: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **badge_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeat_badge_widget**
> heartbeat_badge_widget(badge_token)

Heartbeat Badge Widget

Return a cacheable public SVG status badge resolved by the read-only badge token.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    badge_token = 'badge_token_example' # str | 

    try:
        # Heartbeat Badge Widget
        api_instance.heartbeat_badge_widget(badge_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_badge_widget: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **badge_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeat_chart24h**
> heartbeat_chart24h(ping_token)

Heartbeat Chart 24H

Return a cacheable 24h availability bar SVG for a heartbeat.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    ping_token = 'ping_token_example' # str | 

    try:
        # Heartbeat Chart 24H
        api_instance.heartbeat_chart24h(ping_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_chart24h: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ping_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeat_chart90d**
> heartbeat_chart90d(ping_token)

Heartbeat Chart 90D

Return a cacheable 90-day availability bar SVG for a heartbeat.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    ping_token = 'ping_token_example' # str | 

    try:
        # Heartbeat Chart 90D
        api_instance.heartbeat_chart90d(ping_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_chart90d: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ping_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeat_pixel**
> heartbeat_pixel(ping_token)

Heartbeat Pixel

Record a public ping and return a cacheable transparent pixel.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    ping_token = 'ping_token_example' # str | 

    try:
        # Heartbeat Pixel
        api_instance.heartbeat_pixel(ping_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_pixel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ping_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeat_widget**
> heartbeat_widget(ping_token)

Heartbeat Widget

Return a cacheable public SVG badge for a heartbeat status.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    ping_token = 'ping_token_example' # str | 

    try:
        # Heartbeat Widget
        api_instance.heartbeat_widget(ping_token)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->heartbeat_widget: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ping_token** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_heartbeat_monitors**
> UptimeHeartbeatListResponse list_heartbeat_monitors(domain_id, workspace_id)

List Heartbeat Monitors

Return the heartbeat monitors configured for the domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_list_response import UptimeHeartbeatListResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Heartbeat Monitors
        api_response = api_instance.list_heartbeat_monitors(domain_id, workspace_id)
        print("The response of AmICitedUptimeApi->list_heartbeat_monitors:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->list_heartbeat_monitors: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeHeartbeatListResponse**](UptimeHeartbeatListResponse.md)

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

# **list_maintenance_windows**
> UptimeMaintenanceWindowListResponse list_maintenance_windows(workspace_id)

List Maintenance Windows

Return uptime maintenance windows configured for the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_maintenance_window_list_response import UptimeMaintenanceWindowListResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Maintenance Windows
        api_response = api_instance.list_maintenance_windows(workspace_id)
        print("The response of AmICitedUptimeApi->list_maintenance_windows:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->list_maintenance_windows: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeMaintenanceWindowListResponse**](UptimeMaintenanceWindowListResponse.md)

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

# **list_uptime_monitors**
> UptimeMonitorListResponse list_uptime_monitors(domain_id, workspace_id)

List Uptime Monitors

Return the uptime monitors configured for the domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_monitor_list_response import UptimeMonitorListResponse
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Uptime Monitors
        api_response = api_instance.list_uptime_monitors(domain_id, workspace_id)
        print("The response of AmICitedUptimeApi->list_uptime_monitors:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->list_uptime_monitors: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeMonitorListResponse**](UptimeMonitorListResponse.md)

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

# **pause_uptime_monitor**
> UptimeMonitorSchema pause_uptime_monitor(domain_id, monitor_id, workspace_id)

Pause Uptime Monitor

Pause a monitor (checks stop; history is retained).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_monitor_schema import UptimeMonitorSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Pause Uptime Monitor
        api_response = api_instance.pause_uptime_monitor(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->pause_uptime_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->pause_uptime_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeMonitorSchema**](UptimeMonitorSchema.md)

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

# **ping_heartbeat_get**
> object ping_heartbeat_get(ping_token)

Ping Heartbeat Get

Record a free public heartbeat ping via GET.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    ping_token = 'ping_token_example' # str | 

    try:
        # Ping Heartbeat Get
        api_response = api_instance.ping_heartbeat_get(ping_token)
        print("The response of AmICitedUptimeApi->ping_heartbeat_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->ping_heartbeat_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ping_token** | **str**|  | 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ping_heartbeat_post**
> object ping_heartbeat_post(ping_token)

Ping Heartbeat Post

Record a free public heartbeat ping via POST.

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    ping_token = 'ping_token_example' # str | 

    try:
        # Ping Heartbeat Post
        api_response = api_instance.ping_heartbeat_post(ping_token)
        print("The response of AmICitedUptimeApi->ping_heartbeat_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->ping_heartbeat_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ping_token** | **str**|  | 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reset_heartbeat_token**
> UptimeHeartbeatSchema reset_heartbeat_token(domain_id, heartbeat_id, workspace_id)

Reset Heartbeat Token

Regenerate a heartbeat monitor's public ping token.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Reset Heartbeat Token
        api_response = api_instance.reset_heartbeat_token(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->reset_heartbeat_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->reset_heartbeat_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeHeartbeatSchema**](UptimeHeartbeatSchema.md)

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

# **resume_uptime_monitor**
> UptimeMonitorSchema resume_uptime_monitor(domain_id, monitor_id, workspace_id)

Resume Uptime Monitor

Resume a paused monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_monitor_schema import UptimeMonitorSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Resume Uptime Monitor
        api_response = api_instance.resume_uptime_monitor(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->resume_uptime_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->resume_uptime_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeMonitorSchema**](UptimeMonitorSchema.md)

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

# **revoke_heartbeat_badge**
> UptimeHeartbeatSchema revoke_heartbeat_badge(domain_id, heartbeat_id, workspace_id)

Revoke Heartbeat Badge

Revoke the public badge token of a heartbeat monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Revoke Heartbeat Badge
        api_response = api_instance.revoke_heartbeat_badge(domain_id, heartbeat_id, workspace_id)
        print("The response of AmICitedUptimeApi->revoke_heartbeat_badge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->revoke_heartbeat_badge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**UptimeHeartbeatSchema**](UptimeHeartbeatSchema.md)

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

# **revoke_uptime_badge**
> Completed revoke_uptime_badge(domain_id, monitor_id, workspace_id)

Revoke Uptime Badge

Revoke the public uptime badge token for a monitor.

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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Revoke Uptime Badge
        api_response = api_instance.revoke_uptime_badge(domain_id, monitor_id, workspace_id)
        print("The response of AmICitedUptimeApi->revoke_uptime_badge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->revoke_uptime_badge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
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

# **set_heartbeat_incident_comment**
> Completed set_heartbeat_incident_comment(domain_id, heartbeat_id, incident_id, workspace_id, uptime_incident_comment_request)

Set Heartbeat Incident Comment

Set (or clear) the user's note on a heartbeat incident.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.uptime_incident_comment_request import UptimeIncidentCommentRequest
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    incident_id = 'incident_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_incident_comment_request = flowhunt.UptimeIncidentCommentRequest() # UptimeIncidentCommentRequest | 

    try:
        # Set Heartbeat Incident Comment
        api_response = api_instance.set_heartbeat_incident_comment(domain_id, heartbeat_id, incident_id, workspace_id, uptime_incident_comment_request)
        print("The response of AmICitedUptimeApi->set_heartbeat_incident_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->set_heartbeat_incident_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **incident_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_incident_comment_request** | [**UptimeIncidentCommentRequest**](UptimeIncidentCommentRequest.md)|  | 

### Return type

[**Completed**](Completed.md)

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

# **set_uptime_incident_comment**
> Completed set_uptime_incident_comment(domain_id, monitor_id, incident_id, workspace_id, uptime_incident_comment_request)

Set Uptime Incident Comment

Set (or clear) the user's comment on an incident.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.uptime_incident_comment_request import UptimeIncidentCommentRequest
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    incident_id = 'incident_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_incident_comment_request = flowhunt.UptimeIncidentCommentRequest() # UptimeIncidentCommentRequest | 

    try:
        # Set Uptime Incident Comment
        api_response = api_instance.set_uptime_incident_comment(domain_id, monitor_id, incident_id, workspace_id, uptime_incident_comment_request)
        print("The response of AmICitedUptimeApi->set_uptime_incident_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->set_uptime_incident_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **incident_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_incident_comment_request** | [**UptimeIncidentCommentRequest**](UptimeIncidentCommentRequest.md)|  | 

### Return type

[**Completed**](Completed.md)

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

# **test_uptime_alert_channel**
> Completed test_uptime_alert_channel(domain_id, monitor_id, workspace_id, uptime_alert_channel_test_request)

Test Uptime Alert Channel

Send one unsaved test notification to an alert channel.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.uptime_alert_channel_test_request import UptimeAlertChannelTestRequest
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_alert_channel_test_request = flowhunt.UptimeAlertChannelTestRequest() # UptimeAlertChannelTestRequest | 

    try:
        # Test Uptime Alert Channel
        api_response = api_instance.test_uptime_alert_channel(domain_id, monitor_id, workspace_id, uptime_alert_channel_test_request)
        print("The response of AmICitedUptimeApi->test_uptime_alert_channel:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->test_uptime_alert_channel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_alert_channel_test_request** | [**UptimeAlertChannelTestRequest**](UptimeAlertChannelTestRequest.md)|  | 

### Return type

[**Completed**](Completed.md)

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

# **unsubscribe_uptime_alerts**
> str unsubscribe_uptime_alerts(token)

Unsubscribe Uptime Alerts

Unsubscribe a recipient from a monitor's alerts (from the email footer).

### Example


```python
import flowhunt
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    token = 'token_example' # str | Signed unsubscribe token

    try:
        # Unsubscribe Uptime Alerts
        api_response = api_instance.unsubscribe_uptime_alerts(token)
        print("The response of AmICitedUptimeApi->unsubscribe_uptime_alerts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->unsubscribe_uptime_alerts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| Signed unsubscribe token | 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_heartbeat_monitor**
> UptimeHeartbeatSchema update_heartbeat_monitor(domain_id, heartbeat_id, workspace_id, uptime_heartbeat_update_request)

Update Heartbeat Monitor

Update a heartbeat monitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_heartbeat_schema import UptimeHeartbeatSchema
from flowhunt.models.uptime_heartbeat_update_request import UptimeHeartbeatUpdateRequest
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    heartbeat_id = 'heartbeat_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_heartbeat_update_request = flowhunt.UptimeHeartbeatUpdateRequest() # UptimeHeartbeatUpdateRequest | 

    try:
        # Update Heartbeat Monitor
        api_response = api_instance.update_heartbeat_monitor(domain_id, heartbeat_id, workspace_id, uptime_heartbeat_update_request)
        print("The response of AmICitedUptimeApi->update_heartbeat_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->update_heartbeat_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **heartbeat_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_heartbeat_update_request** | [**UptimeHeartbeatUpdateRequest**](UptimeHeartbeatUpdateRequest.md)|  | 

### Return type

[**UptimeHeartbeatSchema**](UptimeHeartbeatSchema.md)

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

# **update_maintenance_window**
> UptimeMaintenanceWindowSchema update_maintenance_window(window_id, workspace_id, uptime_maintenance_window_update_request)

Update Maintenance Window

Update an uptime maintenance window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_maintenance_window_schema import UptimeMaintenanceWindowSchema
from flowhunt.models.uptime_maintenance_window_update_request import UptimeMaintenanceWindowUpdateRequest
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    window_id = 'window_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_maintenance_window_update_request = flowhunt.UptimeMaintenanceWindowUpdateRequest() # UptimeMaintenanceWindowUpdateRequest | 

    try:
        # Update Maintenance Window
        api_response = api_instance.update_maintenance_window(window_id, workspace_id, uptime_maintenance_window_update_request)
        print("The response of AmICitedUptimeApi->update_maintenance_window:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->update_maintenance_window: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **window_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_maintenance_window_update_request** | [**UptimeMaintenanceWindowUpdateRequest**](UptimeMaintenanceWindowUpdateRequest.md)|  | 

### Return type

[**UptimeMaintenanceWindowSchema**](UptimeMaintenanceWindowSchema.md)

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

# **update_uptime_monitor**
> UptimeMonitorSchema update_uptime_monitor(domain_id, monitor_id, workspace_id, uptime_monitor_update_request)

Update Uptime Monitor

Mutate a monitor's configuration fields.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.uptime_monitor_schema import UptimeMonitorSchema
from flowhunt.models.uptime_monitor_update_request import UptimeMonitorUpdateRequest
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
    api_instance = flowhunt.AmICitedUptimeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    monitor_id = 'monitor_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    uptime_monitor_update_request = flowhunt.UptimeMonitorUpdateRequest() # UptimeMonitorUpdateRequest | 

    try:
        # Update Uptime Monitor
        api_response = api_instance.update_uptime_monitor(domain_id, monitor_id, workspace_id, uptime_monitor_update_request)
        print("The response of AmICitedUptimeApi->update_uptime_monitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedUptimeApi->update_uptime_monitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **monitor_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **uptime_monitor_update_request** | [**UptimeMonitorUpdateRequest**](UptimeMonitorUpdateRequest.md)|  | 

### Return type

[**UptimeMonitorSchema**](UptimeMonitorSchema.md)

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

