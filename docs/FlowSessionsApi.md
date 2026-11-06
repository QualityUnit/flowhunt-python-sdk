# flowhunt.FlowSessionsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**apply_improved_prompt**](FlowSessionsApi.md#apply_improved_prompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/apply | Apply Improved Prompt
[**delete_chatbot_session_view**](FlowSessionsApi.md#delete_chatbot_session_view) | **DELETE** /v2/chatbots/sessions/{session_id} | Delete Chatbot Session View
[**get_chart_feedback**](FlowSessionsApi.md#get_chart_feedback) | **POST** /v2/chatbots/sessions/charts | Get Chart Feedback
[**get_chart_session_duration**](FlowSessionsApi.md#get_chart_session_duration) | **POST** /v2/chatbots/sessions/chart_session_duration | Get Chart Session Duration
[**get_chatbot_session_view**](FlowSessionsApi.md#get_chatbot_session_view) | **GET** /v2/chatbots/sessions/{session_id} | Get Chatbot Session View
[**get_chatbot_sessions_csv_export_status**](FlowSessionsApi.md#get_chatbot_sessions_csv_export_status) | **GET** /v2/chatbots/sessions/search/export-csv/{task_id} | Get Chatbot Sessions Csv Export Status
[**get_tool_calls_chart_feedback**](FlowSessionsApi.md#get_tool_calls_chart_feedback) | **POST** /v2/chatbots/sessions/chart_tool_calls | Get Tool Calls Chart Feedback
[**improve_prompt_from_history**](FlowSessionsApi.md#improve_prompt_from_history) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt | Improve Prompt From History
[**poll_improved_prompt**](FlowSessionsApi.md#poll_improved_prompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/status | Poll Improved Prompt
[**search_chatbot_sessions_view**](FlowSessionsApi.md#search_chatbot_sessions_view) | **POST** /v2/chatbots/sessions/search | Search Chatbot Sessions View
[**search_flow_event**](FlowSessionsApi.md#search_flow_event) | **POST** /v2/chatbots/sessions/search_event | Search Flow Event
[**start_chatbot_sessions_csv_export**](FlowSessionsApi.md#start_chatbot_sessions_csv_export) | **POST** /v2/chatbots/sessions/search/export-csv | Start Chatbot Sessions Csv Export
[**update_chatbot_session_view**](FlowSessionsApi.md#update_chatbot_session_view) | **PUT** /v2/chatbots/sessions/{session_id} | Update Chatbot Session View


# **apply_improved_prompt**
> Completed apply_improved_prompt(session_id, workspace_id, apply_improved_prompt_request)

Apply Improved Prompt

Write a reviewed system prompt and publish the AI Studio flow.

For an AI Studio agent this updates the selected prompt in the saved draft,
then publishes that whole draft before returning success. Agent-team
projects have no draft/publish concept, so an AI Projects agent is refused
(400) rather than written live.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.apply_improved_prompt_request import ApplyImprovedPromptRequest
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    apply_improved_prompt_request = flowhunt.ApplyImprovedPromptRequest() # ApplyImprovedPromptRequest | 

    try:
        # Apply Improved Prompt
        api_response = api_instance.apply_improved_prompt(session_id, workspace_id, apply_improved_prompt_request)
        print("The response of FlowSessionsApi->apply_improved_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->apply_improved_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **apply_improved_prompt_request** | [**ApplyImprovedPromptRequest**](ApplyImprovedPromptRequest.md)|  | 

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

# **delete_chatbot_session_view**
> Completed delete_chatbot_session_view(session_id, workspace_id)

Delete Chatbot Session View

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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Chatbot Session View
        api_response = api_instance.delete_chatbot_session_view(session_id, workspace_id)
        print("The response of FlowSessionsApi->delete_chatbot_session_view:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->delete_chatbot_session_view: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 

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

# **get_chart_feedback**
> FeedbackChartResponse get_chart_feedback(workspace_id, session_charts_request)

Get Chart Feedback

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.feedback_chart_response import FeedbackChartResponse
from flowhunt.models.session_charts_request import SessionChartsRequest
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    session_charts_request = flowhunt.SessionChartsRequest() # SessionChartsRequest | 

    try:
        # Get Chart Feedback
        api_response = api_instance.get_chart_feedback(workspace_id, session_charts_request)
        print("The response of FlowSessionsApi->get_chart_feedback:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->get_chart_feedback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **session_charts_request** | [**SessionChartsRequest**](SessionChartsRequest.md)|  | 

### Return type

[**FeedbackChartResponse**](FeedbackChartResponse.md)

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

# **get_chart_session_duration**
> ChartSessionDurationResponse get_chart_session_duration(workspace_id, session_charts_request)

Get Chart Session Duration

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chart_session_duration_response import ChartSessionDurationResponse
from flowhunt.models.session_charts_request import SessionChartsRequest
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    session_charts_request = flowhunt.SessionChartsRequest() # SessionChartsRequest | 

    try:
        # Get Chart Session Duration
        api_response = api_instance.get_chart_session_duration(workspace_id, session_charts_request)
        print("The response of FlowSessionsApi->get_chart_session_duration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->get_chart_session_duration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **session_charts_request** | [**SessionChartsRequest**](SessionChartsRequest.md)|  | 

### Return type

[**ChartSessionDurationResponse**](ChartSessionDurationResponse.md)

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

# **get_chatbot_session_view**
> FlowSessionViewResponse get_chatbot_session_view(session_id, workspace_id)

Get Chatbot Session View

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_view_response import FlowSessionViewResponse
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Chatbot Session View
        api_response = api_instance.get_chatbot_session_view(session_id, workspace_id)
        print("The response of FlowSessionsApi->get_chatbot_session_view:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->get_chatbot_session_view: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**FlowSessionViewResponse**](FlowSessionViewResponse.md)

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

# **get_chatbot_sessions_csv_export_status**
> TaskResponse get_chatbot_sessions_csv_export_status(task_id, workspace_id)

Get Chatbot Sessions Csv Export Status

Poll an async chatbot-history CSV export.

On SUCCESS the ``result`` field carries a presigned URL to the CSV.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.task_response import TaskResponse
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    task_id = 'task_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Chatbot Sessions Csv Export Status
        api_response = api_instance.get_chatbot_sessions_csv_export_status(task_id, workspace_id)
        print("The response of FlowSessionsApi->get_chatbot_sessions_csv_export_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->get_chatbot_sessions_csv_export_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **task_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**TaskResponse**](TaskResponse.md)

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

# **get_tool_calls_chart_feedback**
> List[ToolCallFeedbackResponse] get_tool_calls_chart_feedback(workspace_id, charts_feedback_request)

Get Tool Calls Chart Feedback

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.charts_feedback_request import ChartsFeedbackRequest
from flowhunt.models.tool_call_feedback_response import ToolCallFeedbackResponse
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    charts_feedback_request = flowhunt.ChartsFeedbackRequest() # ChartsFeedbackRequest | 

    try:
        # Get Tool Calls Chart Feedback
        api_response = api_instance.get_tool_calls_chart_feedback(workspace_id, charts_feedback_request)
        print("The response of FlowSessionsApi->get_tool_calls_chart_feedback:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->get_tool_calls_chart_feedback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **charts_feedback_request** | [**ChartsFeedbackRequest**](ChartsFeedbackRequest.md)|  | 

### Return type

[**List[ToolCallFeedbackResponse]**](ToolCallFeedbackResponse.md)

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

# **improve_prompt_from_history**
> ImprovedPromptFromHistoryResponse improve_prompt_from_history(session_id, workspace_id, improve_prompt_from_history_request)

Improve Prompt From History

Suggest a system-prompt change for the agent that ran this session.

The transcript and the agent's current prompt are resolved server-side —
the caller sends only its annotation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.improve_prompt_from_history_request import ImprovePromptFromHistoryRequest
from flowhunt.models.improved_prompt_from_history_response import ImprovedPromptFromHistoryResponse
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    improve_prompt_from_history_request = flowhunt.ImprovePromptFromHistoryRequest() # ImprovePromptFromHistoryRequest | 

    try:
        # Improve Prompt From History
        api_response = api_instance.improve_prompt_from_history(session_id, workspace_id, improve_prompt_from_history_request)
        print("The response of FlowSessionsApi->improve_prompt_from_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->improve_prompt_from_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **improve_prompt_from_history_request** | [**ImprovePromptFromHistoryRequest**](ImprovePromptFromHistoryRequest.md)|  | 

### Return type

[**ImprovedPromptFromHistoryResponse**](ImprovedPromptFromHistoryResponse.md)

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

# **poll_improved_prompt**
> ImprovedPromptFromHistoryResponse poll_improved_prompt(session_id, workspace_id, poll_improved_prompt_request)

Poll Improved Prompt

Poll a rewrite started by ``improve_prompt``.

Returns PENDING while the suggester flow runs, then the parsed suggestion
(SUCCESS) or no suggestion (FAILED). The suggester is never waited on inside
a request — this is polled on a timer instead.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.improved_prompt_from_history_response import ImprovedPromptFromHistoryResponse
from flowhunt.models.poll_improved_prompt_request import PollImprovedPromptRequest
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    poll_improved_prompt_request = flowhunt.PollImprovedPromptRequest() # PollImprovedPromptRequest | 

    try:
        # Poll Improved Prompt
        api_response = api_instance.poll_improved_prompt(session_id, workspace_id, poll_improved_prompt_request)
        print("The response of FlowSessionsApi->poll_improved_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->poll_improved_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **poll_improved_prompt_request** | [**PollImprovedPromptRequest**](PollImprovedPromptRequest.md)|  | 

### Return type

[**ImprovedPromptFromHistoryResponse**](ImprovedPromptFromHistoryResponse.md)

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

# **search_chatbot_sessions_view**
> List[FlowSessionViewResponse] search_chatbot_sessions_view(workspace_id, flow_session_view_search_request)

Search Chatbot Sessions View

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_view_response import FlowSessionViewResponse
from flowhunt.models.flow_session_view_search_request import FlowSessionViewSearchRequest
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_session_view_search_request = flowhunt.FlowSessionViewSearchRequest() # FlowSessionViewSearchRequest | 

    try:
        # Search Chatbot Sessions View
        api_response = api_instance.search_chatbot_sessions_view(workspace_id, flow_session_view_search_request)
        print("The response of FlowSessionsApi->search_chatbot_sessions_view:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->search_chatbot_sessions_view: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_session_view_search_request** | [**FlowSessionViewSearchRequest**](FlowSessionViewSearchRequest.md)|  | 

### Return type

[**List[FlowSessionViewResponse]**](FlowSessionViewResponse.md)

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

# **search_flow_event**
> List[FlowEventsSearchResponse] search_flow_event(workspace_id, flow_events_search_request)

Search Flow Event

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_events_search_request import FlowEventsSearchRequest
from flowhunt.models.flow_events_search_response import FlowEventsSearchResponse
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_events_search_request = flowhunt.FlowEventsSearchRequest() # FlowEventsSearchRequest | 

    try:
        # Search Flow Event
        api_response = api_instance.search_flow_event(workspace_id, flow_events_search_request)
        print("The response of FlowSessionsApi->search_flow_event:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->search_flow_event: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_events_search_request** | [**FlowEventsSearchRequest**](FlowEventsSearchRequest.md)|  | 

### Return type

[**List[FlowEventsSearchResponse]**](FlowEventsSearchResponse.md)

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

# **start_chatbot_sessions_csv_export**
> TaskResponse start_chatbot_sessions_csv_export(workspace_id, flow_session_view_export_request)

Start Chatbot Sessions Csv Export

Start an async CSV export of the current chatbot session view scope.

Returns a task id; poll ``GET /search/export-csv/{task_id}`` for the
presigned download URL.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_view_export_request import FlowSessionViewExportRequest
from flowhunt.models.task_response import TaskResponse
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_session_view_export_request = flowhunt.FlowSessionViewExportRequest() # FlowSessionViewExportRequest | 

    try:
        # Start Chatbot Sessions Csv Export
        api_response = api_instance.start_chatbot_sessions_csv_export(workspace_id, flow_session_view_export_request)
        print("The response of FlowSessionsApi->start_chatbot_sessions_csv_export:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->start_chatbot_sessions_csv_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_session_view_export_request** | [**FlowSessionViewExportRequest**](FlowSessionViewExportRequest.md)|  | 

### Return type

[**TaskResponse**](TaskResponse.md)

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

# **update_chatbot_session_view**
> FlowSessionViewResponse update_chatbot_session_view(session_id, workspace_id, flow_session_view_update_request)

Update Chatbot Session View

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_view_response import FlowSessionViewResponse
from flowhunt.models.flow_session_view_update_request import FlowSessionViewUpdateRequest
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
    api_instance = flowhunt.FlowSessionsApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    flow_session_view_update_request = flowhunt.FlowSessionViewUpdateRequest() # FlowSessionViewUpdateRequest | 

    try:
        # Update Chatbot Session View
        api_response = api_instance.update_chatbot_session_view(session_id, workspace_id, flow_session_view_update_request)
        print("The response of FlowSessionsApi->update_chatbot_session_view:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowSessionsApi->update_chatbot_session_view: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **flow_session_view_update_request** | [**FlowSessionViewUpdateRequest**](FlowSessionViewUpdateRequest.md)|  | 

### Return type

[**FlowSessionViewResponse**](FlowSessionViewResponse.md)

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

