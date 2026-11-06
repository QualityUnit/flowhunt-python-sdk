# flowhunt.AmICitedReportSchedulesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_report_schedule**](AmICitedReportSchedulesApi.md#create_report_schedule) | **POST** /v2/amicited/report-schedules | Create Report Schedule
[**delete_report_schedule**](AmICitedReportSchedulesApi.md#delete_report_schedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id} | Delete Report Schedule
[**leave_report_schedule**](AmICitedReportSchedulesApi.md#leave_report_schedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id}/recipients/me | Leave Report Schedule
[**list_received_report_schedules**](AmICitedReportSchedulesApi.md#list_received_report_schedules) | **GET** /v2/amicited/report-schedules/received | List Received Report Schedules
[**list_report_schedules**](AmICitedReportSchedulesApi.md#list_report_schedules) | **GET** /v2/amicited/report-schedules | List Report Schedules
[**send_report_schedule_now**](AmICitedReportSchedulesApi.md#send_report_schedule_now) | **POST** /v2/amicited/report-schedules/{schedule_id}/send | Send Report Schedule Now
[**update_report_schedule**](AmICitedReportSchedulesApi.md#update_report_schedule) | **PATCH** /v2/amicited/report-schedules/{schedule_id} | Update Report Schedule


# **create_report_schedule**
> AmICitedReportScheduleResponse create_report_schedule(workspace_id, am_i_cited_report_schedule_create_request)

Create Report Schedule

Schedule a recurring report email for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_report_schedule_create_request import AmICitedReportScheduleCreateRequest
from flowhunt.models.am_i_cited_report_schedule_response import AmICitedReportScheduleResponse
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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_report_schedule_create_request = flowhunt.AmICitedReportScheduleCreateRequest() # AmICitedReportScheduleCreateRequest | 

    try:
        # Create Report Schedule
        api_response = api_instance.create_report_schedule(workspace_id, am_i_cited_report_schedule_create_request)
        print("The response of AmICitedReportSchedulesApi->create_report_schedule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->create_report_schedule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_report_schedule_create_request** | [**AmICitedReportScheduleCreateRequest**](AmICitedReportScheduleCreateRequest.md)|  | 

### Return type

[**AmICitedReportScheduleResponse**](AmICitedReportScheduleResponse.md)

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

# **delete_report_schedule**
> Completed delete_report_schedule(schedule_id, workspace_id)

Delete Report Schedule

Delete a scheduled report email.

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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    schedule_id = 'schedule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Report Schedule
        api_response = api_instance.delete_report_schedule(schedule_id, workspace_id)
        print("The response of AmICitedReportSchedulesApi->delete_report_schedule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->delete_report_schedule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | **str**|  | 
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

# **leave_report_schedule**
> Completed leave_report_schedule(schedule_id, workspace_id)

Leave Report Schedule

Stop mailing the current user this scheduled report.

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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    schedule_id = 'schedule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Leave Report Schedule
        api_response = api_instance.leave_report_schedule(schedule_id, workspace_id)
        print("The response of AmICitedReportSchedulesApi->leave_report_schedule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->leave_report_schedule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | **str**|  | 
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

# **list_received_report_schedules**
> AmICitedReceivedReportScheduleListResponse list_received_report_schedules(workspace_id)

List Received Report Schedules

Return the scheduled report emails that mail the current user.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_received_report_schedule_list_response import AmICitedReceivedReportScheduleListResponse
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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Received Report Schedules
        api_response = api_instance.list_received_report_schedules(workspace_id)
        print("The response of AmICitedReportSchedulesApi->list_received_report_schedules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->list_received_report_schedules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedReceivedReportScheduleListResponse**](AmICitedReceivedReportScheduleListResponse.md)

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

# **list_report_schedules**
> AmICitedReportScheduleListResponse list_report_schedules(workspace_id, domain_id)

List Report Schedules

Return one domain's scheduled report emails.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_report_schedule_list_response import AmICitedReportScheduleListResponse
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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Tracked domain

    try:
        # List Report Schedules
        api_response = api_instance.list_report_schedules(workspace_id, domain_id)
        print("The response of AmICitedReportSchedulesApi->list_report_schedules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->list_report_schedules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Tracked domain | 

### Return type

[**AmICitedReportScheduleListResponse**](AmICitedReportScheduleListResponse.md)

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

# **send_report_schedule_now**
> AmICitedReportScheduleSendResponse send_report_schedule_now(schedule_id, workspace_id)

Send Report Schedule Now

Send the scheduled email to its recipients now, as a test.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_report_schedule_send_response import AmICitedReportScheduleSendResponse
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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    schedule_id = 'schedule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Send Report Schedule Now
        api_response = api_instance.send_report_schedule_now(schedule_id, workspace_id)
        print("The response of AmICitedReportSchedulesApi->send_report_schedule_now:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->send_report_schedule_now: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedReportScheduleSendResponse**](AmICitedReportScheduleSendResponse.md)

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

# **update_report_schedule**
> AmICitedReportScheduleResponse update_report_schedule(schedule_id, workspace_id, am_i_cited_report_schedule_update_request)

Update Report Schedule

Edit a scheduled report email.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_report_schedule_response import AmICitedReportScheduleResponse
from flowhunt.models.am_i_cited_report_schedule_update_request import AmICitedReportScheduleUpdateRequest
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
    api_instance = flowhunt.AmICitedReportSchedulesApi(api_client)
    schedule_id = 'schedule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_report_schedule_update_request = flowhunt.AmICitedReportScheduleUpdateRequest() # AmICitedReportScheduleUpdateRequest | 

    try:
        # Update Report Schedule
        api_response = api_instance.update_report_schedule(schedule_id, workspace_id, am_i_cited_report_schedule_update_request)
        print("The response of AmICitedReportSchedulesApi->update_report_schedule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedReportSchedulesApi->update_report_schedule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_report_schedule_update_request** | [**AmICitedReportScheduleUpdateRequest**](AmICitedReportScheduleUpdateRequest.md)|  | 

### Return type

[**AmICitedReportScheduleResponse**](AmICitedReportScheduleResponse.md)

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

