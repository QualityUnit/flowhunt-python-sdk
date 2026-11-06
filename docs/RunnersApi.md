# flowhunt.RunnersApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_runner**](RunnersApi.md#delete_runner) | **DELETE** /v2/runners/{runner_id} | Delete Runner
[**list_runners**](RunnersApi.md#list_runners) | **GET** /v2/runners/ | List Runners
[**register_runner**](RunnersApi.md#register_runner) | **POST** /v2/runners/register | Register Runner
[**runner_activity_event**](RunnersApi.md#runner_activity_event) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/event | Runner Activity Event
[**runner_claim**](RunnersApi.md#runner_claim) | **POST** /v2/runners/{runner_id}/claim | Runner Claim
[**runner_heartbeat**](RunnersApi.md#runner_heartbeat) | **POST** /v2/runners/{runner_id}/heartbeat | Runner Heartbeat
[**runner_log**](RunnersApi.md#runner_log) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/log | Runner Log
[**runner_result**](RunnersApi.md#runner_result) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/result | Runner Result


# **delete_runner**
> Completed delete_runner(runner_id, workspace_id)

Delete Runner

### Example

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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    runner_id = 'runner_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Runner
        api_response = api_instance.delete_runner(runner_id, workspace_id)
        print("The response of RunnersApi->delete_runner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RunnersApi->delete_runner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **runner_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**Completed**](Completed.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_runners**
> RunnerListResponse list_runners(workspace_id)

List Runners

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_list_response import RunnerListResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Runners
        api_response = api_instance.list_runners(workspace_id)
        print("The response of RunnersApi->list_runners:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RunnersApi->list_runners: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**RunnerListResponse**](RunnerListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **register_runner**
> RunnerRegisterResponse register_runner(workspace_id, runner_register_request)

Register Runner

Bootstrap a new runner.

The daemon first completes a normal PKCE login (`/v2/auth/oauth/*`)
and arrives here holding a user-scoped Bearer token. This endpoint
creates the runner row, issues a fresh OAuth2 token pair tagged with
the new `runner_id`, **revokes the bootstrap token**, and returns the
runner-scoped pair. The daemon overwrites its on-disk config with
those tokens and uses them for every subsequent call.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_register_request import RunnerRegisterRequest
from flowhunt.models.runner_register_response import RunnerRegisterResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    runner_register_request = flowhunt.RunnerRegisterRequest() # RunnerRegisterRequest | 

    try:
        # Register Runner
        api_response = api_instance.register_runner(workspace_id, runner_register_request)
        print("The response of RunnersApi->register_runner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RunnersApi->register_runner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **runner_register_request** | [**RunnerRegisterRequest**](RunnerRegisterRequest.md)|  | 

### Return type

[**RunnerRegisterResponse**](RunnerRegisterResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runner_activity_event**
> runner_activity_event(runner_id, issue_id, runner_activity_event_request)

Runner Activity Event

Stream a tool-call / thinking activity event into the run transcript.

Unlike `/log`, these carry no issue-thread value, so they are recorded
only as flow_events for the Runs-tab timeline + transcript (#6375 Tier 2),
not as issue comments. Uses its OWN rate-limit bucket (not `log`'s) so the
~10x-higher activity volume can't starve the human-readable comment thread
that `/log` feeds; refreshes the same stall watchdog so a tool-heavy run
with little prose isn't reaped.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_activity_event_request import RunnerActivityEventRequest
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    runner_id = 'runner_id_example' # str | 
    issue_id = 'issue_id_example' # str | 
    runner_activity_event_request = flowhunt.RunnerActivityEventRequest() # RunnerActivityEventRequest | 

    try:
        # Runner Activity Event
        api_instance.runner_activity_event(runner_id, issue_id, runner_activity_event_request)
    except Exception as e:
        print("Exception when calling RunnersApi->runner_activity_event: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **runner_id** | **str**|  | 
 **issue_id** | **str**|  | 
 **runner_activity_event_request** | [**RunnerActivityEventRequest**](RunnerActivityEventRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runner_claim**
> RunnerClaimResponse runner_claim(runner_id)

Runner Claim

Short-poll: pop one task off this runner's Redis queue.

Returns 204 No Content when the queue is empty (daemons sleep ~5s
between polls). When a task is returned, the daemon is responsible
for eventually calling `/result` — there is no per-task lease, so a
runner crash mid-task results in the task being reaped by the
stalled-task watchdog rather than re-claimed.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_claim_response import RunnerClaimResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    runner_id = 'runner_id_example' # str | 

    try:
        # Runner Claim
        api_response = api_instance.runner_claim(runner_id)
        print("The response of RunnersApi->runner_claim:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RunnersApi->runner_claim: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **runner_id** | **str**|  | 

### Return type

[**RunnerClaimResponse**](RunnerClaimResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runner_heartbeat**
> runner_heartbeat(runner_id, runner_heartbeat_request)

Runner Heartbeat

Daemon liveness ping. Refreshes `runners.last_seen_at` so the picker
UI can grey out runners that haven't checked in recently.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_heartbeat_request import RunnerHeartbeatRequest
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    runner_id = 'runner_id_example' # str | 
    runner_heartbeat_request = flowhunt.RunnerHeartbeatRequest() # RunnerHeartbeatRequest | 

    try:
        # Runner Heartbeat
        api_instance.runner_heartbeat(runner_id, runner_heartbeat_request)
    except Exception as e:
        print("Exception when calling RunnersApi->runner_heartbeat: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **runner_id** | **str**|  | 
 **runner_heartbeat_request** | [**RunnerHeartbeatRequest**](RunnerHeartbeatRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runner_log**
> runner_log(runner_id, issue_id, runner_log_request)

Runner Log

Append a `runner_log`-typed comment AND refresh the stall watchdog.

The issue is looked up by `issue_id` alone (without workspace_id) on
purpose — workspace lookup would require an extra round-trip and the
`runner_id` check on the bearer token already constrains the caller
to their own workspace via the runners table.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_log_request import RunnerLogRequest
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    runner_id = 'runner_id_example' # str | 
    issue_id = 'issue_id_example' # str | 
    runner_log_request = flowhunt.RunnerLogRequest() # RunnerLogRequest | 

    try:
        # Runner Log
        api_instance.runner_log(runner_id, issue_id, runner_log_request)
    except Exception as e:
        print("Exception when calling RunnersApi->runner_log: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **runner_id** | **str**|  | 
 **issue_id** | **str**|  | 
 **runner_log_request** | [**RunnerLogRequest**](RunnerLogRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runner_result**
> runner_result(runner_id, issue_id, runner_result_request)

Runner Result

Terminal report from the runner. Flips status, appends summary.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.runner_result_request import RunnerResultRequest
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.RunnersApi(api_client)
    runner_id = 'runner_id_example' # str | 
    issue_id = 'issue_id_example' # str | 
    runner_result_request = flowhunt.RunnerResultRequest() # RunnerResultRequest | 

    try:
        # Runner Result
        api_instance.runner_result(runner_id, issue_id, runner_result_request)
    except Exception as e:
        print("Exception when calling RunnersApi->runner_result: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **runner_id** | **str**|  | 
 **issue_id** | **str**|  | 
 **runner_result_request** | [**RunnerResultRequest**](RunnerResultRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

