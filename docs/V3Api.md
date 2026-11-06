# flowhunt.V3Api

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_flow_session_v3**](V3Api.md#cancel_flow_session_v3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3
[**check_migration_readiness**](V3Api.md#check_migration_readiness) | **GET** /v3/flows/{flow_id}/migration-readiness | Check Migration Readiness
[**create_chatbot_session_v3**](V3Api.md#create_chatbot_session_v3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3
[**create_flow_session_v3**](V3Api.md#create_flow_session_v3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3
[**create_message_feedback_v3**](V3Api.md#create_message_feedback_v3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3
[**create_v3_flow_assistant_session**](V3Api.md#create_v3_flow_assistant_session) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
[**delete_attachment_v3**](V3Api.md#delete_attachment_v3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3
[**fire_chat_hook_v3**](V3Api.md#fire_chat_hook_v3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3
[**fire_session_closed**](V3Api.md#fire_session_closed) | **POST** /v3/flows/{flow_id}/sessions/{session_id}/fire-session-closed | Fire Session Closed
[**get_all_components_v3**](V3Api.md#get_all_components_v3) | **GET** /v3/flows/components/all | Get All Components V3
[**get_artefact_content_v3**](V3Api.md#get_artefact_content_v3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content
[**get_attachments_v3**](V3Api.md#get_attachments_v3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3
[**get_tool**](V3Api.md#get_tool) | **GET** /v3/tools/{step_name} | Get Tool
[**get_v3_components**](V3Api.md#get_v3_components) | **GET** /v3/flows/components/v3 | Get V3 Components
[**go_back_v3**](V3Api.md#go_back_v3) | **POST** /v3/flows/sessions/back | Go Back V3
[**invoke_flow_response_v3**](V3Api.md#invoke_flow_response_v3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3
[**invoke_search_v3**](V3Api.md#invoke_search_v3) | **POST** /v3/flows/sessions/search | Invoke Search V3
[**invoke_v3_flow_assistant_response**](V3Api.md#invoke_v3_flow_assistant_response) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
[**list_tools**](V3Api.md#list_tools) | **GET** /v3/tools | List Tools
[**migrate_flow_to_v3**](V3Api.md#migrate_flow_to_v3) | **POST** /v3/flows/{flow_id}/migrate-to-v3 | Migrate Flow To V3
[**poll_flow_response_v3**](V3Api.md#poll_flow_response_v3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3
[**poll_ui_element_assistant**](V3Api.md#poll_ui_element_assistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant
[**poll_v3_flow_assistant_response**](V3Api.md#poll_v3_flow_assistant_response) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
[**resume_hook_v3**](V3Api.md#resume_hook_v3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3
[**start_ui_element_assistant**](V3Api.md#start_ui_element_assistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant
[**update_session_variables_v3**](V3Api.md#update_session_variables_v3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3
[**upload_attachments_v3**](V3Api.md#upload_attachments_v3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3
[**validate_component**](V3Api.md#validate_component) | **POST** /v3/flows/components/{component_id}/validate | Validate Component
[**validate_flow**](V3Api.md#validate_flow) | **POST** /v3/flows/validate | Validate Flow


# **cancel_flow_session_v3**
> Completed cancel_flow_session_v3(x_fh_session_id)

Cancel Flow Session V3

Cancel the in-flight flow session resolved from the session-id header.

### Example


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


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 

    try:
        # Cancel Flow Session V3
        api_response = api_instance.cancel_flow_session_v3(x_fh_session_id)
        print("The response of V3Api->cancel_flow_session_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->cancel_flow_session_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 

### Return type

[**Completed**](Completed.md)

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

# **check_migration_readiness**
> Dict[str, object] check_migration_readiness(flow_id, workspace_id)

Check Migration Readiness

Check if a flow is ready to be migrated to v3.

Returns information about:
- Whether the flow can be migrated
- Current engine version
- Incompatible components (if any)
- List of available v3 components

Args:
    workspace_id: The workspace ID
    flow_id: The flow ID to check
    flow_v3_controller: Injected controller
    user: Current authenticated user

Returns:
    Dict with migration readiness information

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
    api_instance = flowhunt.V3Api(api_client)
    flow_id = 'flow_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Check Migration Readiness
        api_response = api_instance.check_migration_readiness(flow_id, workspace_id)
        print("The response of V3Api->check_migration_readiness:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->check_migration_readiness: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

**Dict[str, object]**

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

# **create_chatbot_session_v3**
> FlowSessionResponse create_chatbot_session_v3(workspace_id, flow_session_create_request)

Create Chatbot Session V3

Create an anonymous chatbot session.

### Example


```python
import flowhunt
from flowhunt.models.flow_session_create_request import FlowSessionCreateRequest
from flowhunt.models.flow_session_response import FlowSessionResponse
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
    api_instance = flowhunt.V3Api(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_session_create_request = flowhunt.FlowSessionCreateRequest() # FlowSessionCreateRequest | 

    try:
        # Create Chatbot Session V3
        api_response = api_instance.create_chatbot_session_v3(workspace_id, flow_session_create_request)
        print("The response of V3Api->create_chatbot_session_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->create_chatbot_session_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_session_create_request** | [**FlowSessionCreateRequest**](FlowSessionCreateRequest.md)|  | 

### Return type

[**FlowSessionResponse**](FlowSessionResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_flow_session_v3**
> FlowSessionResponse create_flow_session_v3(workspace_id, flow_session_create_from_flow_request)

Create Flow Session V3

Create an authenticated flow session, scoped to the caller's workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_create_from_flow_request import FlowSessionCreateFromFlowRequest
from flowhunt.models.flow_session_response import FlowSessionResponse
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
    api_instance = flowhunt.V3Api(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_session_create_from_flow_request = flowhunt.FlowSessionCreateFromFlowRequest() # FlowSessionCreateFromFlowRequest | 

    try:
        # Create Flow Session V3
        api_response = api_instance.create_flow_session_v3(workspace_id, flow_session_create_from_flow_request)
        print("The response of V3Api->create_flow_session_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->create_flow_session_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_session_create_from_flow_request** | [**FlowSessionCreateFromFlowRequest**](FlowSessionCreateFromFlowRequest.md)|  | 

### Return type

[**FlowSessionResponse**](FlowSessionResponse.md)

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

# **create_message_feedback_v3**
> FlowMessageFeedbackResponse create_message_feedback_v3(x_fh_session_id, flow_message_feedback_request)

Create Message Feedback V3

Record thumbs-up/down feedback for a session message.

### Example


```python
import flowhunt
from flowhunt.models.flow_message_feedback_request import FlowMessageFeedbackRequest
from flowhunt.models.flow_message_feedback_response import FlowMessageFeedbackResponse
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_message_feedback_request = flowhunt.FlowMessageFeedbackRequest() # FlowMessageFeedbackRequest | 

    try:
        # Create Message Feedback V3
        api_response = api_instance.create_message_feedback_v3(x_fh_session_id, flow_message_feedback_request)
        print("The response of V3Api->create_message_feedback_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->create_message_feedback_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_message_feedback_request** | [**FlowMessageFeedbackRequest**](FlowMessageFeedbackRequest.md)|  | 

### Return type

[**FlowMessageFeedbackResponse**](FlowMessageFeedbackResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_v3_flow_assistant_session**
> FlowSessionResponse create_v3_flow_assistant_session(workspace_id, flow_assistant_session_create_request)

Create V3 Flow Assistant Session

Create a new assistant session.

Returns session_id and created_at for the new session.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_assistant_session_create_request import FlowAssistantSessionCreateRequest
from flowhunt.models.flow_session_response import FlowSessionResponse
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
    api_instance = flowhunt.V3Api(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_assistant_session_create_request = flowhunt.FlowAssistantSessionCreateRequest() # FlowAssistantSessionCreateRequest | 

    try:
        # Create V3 Flow Assistant Session
        api_response = api_instance.create_v3_flow_assistant_session(workspace_id, flow_assistant_session_create_request)
        print("The response of V3Api->create_v3_flow_assistant_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->create_v3_flow_assistant_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_assistant_session_create_request** | [**FlowAssistantSessionCreateRequest**](FlowAssistantSessionCreateRequest.md)|  | 

### Return type

[**FlowSessionResponse**](FlowSessionResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_attachment_v3**
> Completed delete_attachment_v3(file_id, x_fh_session_id)

Delete Attachment V3

Delete an attachment from the session.

### Example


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


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.V3Api(api_client)
    file_id = 'file_id_example' # str | 
    x_fh_session_id = 'x_fh_session_id_example' # str | 

    try:
        # Delete Attachment V3
        api_response = api_instance.delete_attachment_v3(file_id, x_fh_session_id)
        print("The response of V3Api->delete_attachment_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->delete_attachment_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_id** | **str**|  | 
 **x_fh_session_id** | **str**|  | 

### Return type

[**Completed**](Completed.md)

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

# **fire_chat_hook_v3**
> FlowSessionInvocationResponse fire_chat_hook_v3(x_fh_session_id, flow_session_hook_request)

Fire Chat Hook V3

Fire a chat hook for the session (rate-limited per session).

### Example


```python
import flowhunt
from flowhunt.models.flow_session_hook_request import FlowSessionHookRequest
from flowhunt.models.flow_session_invocation_response import FlowSessionInvocationResponse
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_session_hook_request = flowhunt.FlowSessionHookRequest() # FlowSessionHookRequest | 

    try:
        # Fire Chat Hook V3
        api_response = api_instance.fire_chat_hook_v3(x_fh_session_id, flow_session_hook_request)
        print("The response of V3Api->fire_chat_hook_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->fire_chat_hook_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_session_hook_request** | [**FlowSessionHookRequest**](FlowSessionHookRequest.md)|  | 

### Return type

[**FlowSessionInvocationResponse**](FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fire_session_closed**
> ManualSessionClosedResponse fire_session_closed(flow_id, session_id, workspace_id)

Fire Session Closed

Manually fire the SessionClosed trigger for a live session.

Used from the flow-editor playground so authors can iterate on their
close-session branch without waiting ~3h for the natural idle timer.

Behaviour:
- Loads the DRAFT branch of the flow (the version being authored).
- Validates the flow contains a SessionClosed trigger node.
- Validates the session exists in Redis and belongs to the workspace.
- Rejects (409) when the session is already suppressed/escalated.
- Rejects (400) with the engine's own reason when the close cannot
  start (an invalid DRAFT graph, or a workflow that fails to start),
  and leaves the session unsuppressed so a re-fire is not a false 409.
- Revokes the pending Celery close-session task.
- Marks the session ``session_close_suppressed`` so the scheduled task
  cannot fire after this manual run.
- Synchronously starts the close-session execution; the actual branch
  output streams via the regular session event channel.

Args:
    workspace_id: The workspace ID.
    flow_id: The flow whose SessionClosed branch should fire.
    session_id: The live session id to close.
    flow_v3_controller: Injected controller.
    user: Current authenticated user (must have UPDATE permission on
        the workspace).

Returns:
    ManualSessionClosedResponse with run_id and pending status.

### Example


```python
import flowhunt
from flowhunt.models.manual_session_closed_response import ManualSessionClosedResponse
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
    api_instance = flowhunt.V3Api(api_client)
    flow_id = 'flow_id_example' # str | 
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Fire Session Closed
        api_response = api_instance.fire_session_closed(flow_id, session_id, workspace_id)
        print("The response of V3Api->fire_session_closed:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->fire_session_closed: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_id** | **str**|  | 
 **session_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**ManualSessionClosedResponse**](ManualSessionClosedResponse.md)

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

# **get_all_components_v3**
> Dict[str, object] get_all_components_v3()

Get All Components V3

Get all v3 components with full metadata, organized by category.

Returns V2-compatible component structure with rich metadata including:
- display_name, description, icon
- Parameter definitions with types, defaults, UI field types
- Output field definitions
- Category organization

This endpoint is compatible with the v2 flow editor UI.

Args:
    flow_v3_controller: Injected controller
    user: Current authenticated user

Returns:
    Dict mapping category names to component definitions.
    Example: {"inputs": {"ChatInput": {...}}, "llms": {"OpenAILLM": {...}}}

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
    api_instance = flowhunt.V3Api(api_client)

    try:
        # Get All Components V3
        api_response = api_instance.get_all_components_v3()
        print("The response of V3Api->get_all_components_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->get_all_components_v3: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_artefact_content_v3**
> FlowSessionArtefactContentResponse get_artefact_content_v3(artefact_id, x_fh_session_id)

Get artefact content

Retrieve the content of a specific artefact file created by Deep Agent

### Example


```python
import flowhunt
from flowhunt.models.flow_session_artefact_content_response import FlowSessionArtefactContentResponse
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
    api_instance = flowhunt.V3Api(api_client)
    artefact_id = 'artefact_id_example' # str | 
    x_fh_session_id = 'x_fh_session_id_example' # str | 

    try:
        # Get artefact content
        api_response = api_instance.get_artefact_content_v3(artefact_id, x_fh_session_id)
        print("The response of V3Api->get_artefact_content_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->get_artefact_content_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **artefact_id** | **str**|  | 
 **x_fh_session_id** | **str**|  | 

### Return type

[**FlowSessionArtefactContentResponse**](FlowSessionArtefactContentResponse.md)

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

# **get_attachments_v3**
> List[InhouseAttachment] get_attachments_v3(x_fh_session_id)

Get Attachments V3

List attachments uploaded to the session.

### Example


```python
import flowhunt
from flowhunt.models.inhouse_attachment import InhouseAttachment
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 

    try:
        # Get Attachments V3
        api_response = api_instance.get_attachments_v3(x_fh_session_id)
        print("The response of V3Api->get_attachments_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->get_attachments_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 

### Return type

[**List[InhouseAttachment]**](InhouseAttachment.md)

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

# **get_tool**
> V3ToolResponse get_tool(step_name, workspace_id)

Get Tool

Get a specific tool with full parameter details.

Returns detailed information about a tool including all parameters
that can be configured or locked.

Args:
    workspace_id: The workspace ID
    step_name: The step name to retrieve
    tools_controller: Injected controller
    user: Current authenticated user

Returns:
    V3ToolResponse with full tool details

Raises:
    404: If tool not found

### Example


```python
import flowhunt
from flowhunt.models.v3_tool_response import V3ToolResponse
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
    api_instance = flowhunt.V3Api(api_client)
    step_name = 'step_name_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Tool
        api_response = api_instance.get_tool(step_name, workspace_id)
        print("The response of V3Api->get_tool:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->get_tool: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **step_name** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**V3ToolResponse**](V3ToolResponse.md)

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

# **get_v3_components**
> Dict[str, object] get_v3_components()

Get V3 Components

Get list of v3-compatible components.

Args:
    flow_v3_controller: Injected controller
    user: Current authenticated user

Returns:
    Dict with list of registered v3 components and count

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
    api_instance = flowhunt.V3Api(api_client)

    try:
        # Get V3 Components
        api_response = api_instance.get_v3_components()
        print("The response of V3Api->get_v3_components:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->get_v3_components: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **go_back_v3**
> Completed go_back_v3(x_fh_session_id, flow_session_back_request=flow_session_back_request)

Go Back V3

Return the chat to the Conversation Anchor before the current one.

### Example


```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.flow_session_back_request import FlowSessionBackRequest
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_session_back_request = flowhunt.FlowSessionBackRequest() # FlowSessionBackRequest |  (optional)

    try:
        # Go Back V3
        api_response = api_instance.go_back_v3(x_fh_session_id, flow_session_back_request=flow_session_back_request)
        print("The response of V3Api->go_back_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->go_back_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_session_back_request** | [**FlowSessionBackRequest**](FlowSessionBackRequest.md)|  | [optional] 

### Return type

[**Completed**](Completed.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoke_flow_response_v3**
> FlowSessionInvocationResponse invoke_flow_response_v3(x_fh_session_id, flow_session_invoke_request)

Invoke Flow Response V3

Invoke the flow with a new user message and return the invocation task.

### Example


```python
import flowhunt
from flowhunt.models.flow_session_invocation_response import FlowSessionInvocationResponse
from flowhunt.models.flow_session_invoke_request import FlowSessionInvokeRequest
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_session_invoke_request = flowhunt.FlowSessionInvokeRequest() # FlowSessionInvokeRequest | 

    try:
        # Invoke Flow Response V3
        api_response = api_instance.invoke_flow_response_v3(x_fh_session_id, flow_session_invoke_request)
        print("The response of V3Api->invoke_flow_response_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->invoke_flow_response_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_session_invoke_request** | [**FlowSessionInvokeRequest**](FlowSessionInvokeRequest.md)|  | 

### Return type

[**FlowSessionInvocationResponse**](FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoke_search_v3**
> FlowSessionInvocationResponse invoke_search_v3(x_fh_session_id, flow_session_search_request)

Invoke Search V3

Run the flow from its Search On Type trigger with the typed phrase.

### Example


```python
import flowhunt
from flowhunt.models.flow_session_invocation_response import FlowSessionInvocationResponse
from flowhunt.models.flow_session_search_request import FlowSessionSearchRequest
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_session_search_request = flowhunt.FlowSessionSearchRequest() # FlowSessionSearchRequest | 

    try:
        # Invoke Search V3
        api_response = api_instance.invoke_search_v3(x_fh_session_id, flow_session_search_request)
        print("The response of V3Api->invoke_search_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->invoke_search_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_session_search_request** | [**FlowSessionSearchRequest**](FlowSessionSearchRequest.md)|  | 

### Return type

[**FlowSessionInvocationResponse**](FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoke_v3_flow_assistant_response**
> FlowSessionInvocationResponse invoke_v3_flow_assistant_response(session_id, flow_assistant_invoke_request)

Invoke V3 Flow Assistant Response

Start an assistant invocation.

Returns immediately - client polls for events via invocation_response endpoint.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_assistant_invoke_request import FlowAssistantInvokeRequest
from flowhunt.models.flow_session_invocation_response import FlowSessionInvocationResponse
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
    api_instance = flowhunt.V3Api(api_client)
    session_id = 'session_id_example' # str | 
    flow_assistant_invoke_request = flowhunt.FlowAssistantInvokeRequest() # FlowAssistantInvokeRequest | 

    try:
        # Invoke V3 Flow Assistant Response
        api_response = api_instance.invoke_v3_flow_assistant_response(session_id, flow_assistant_invoke_request)
        print("The response of V3Api->invoke_v3_flow_assistant_response:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->invoke_v3_flow_assistant_response: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **flow_assistant_invoke_request** | [**FlowAssistantInvokeRequest**](FlowAssistantInvokeRequest.md)|  | 

### Return type

[**FlowSessionInvocationResponse**](FlowSessionInvocationResponse.md)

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

# **list_tools**
> V3ToolListResponse list_tools(workspace_id, search=search, category=category)

List Tools

List all available V3 tools.

Returns a list of tools that can be used with AI Agents.
Supports optional search and category filtering.

Args:
    workspace_id: The workspace ID
    search: Optional search query
    category: Optional category filter
    tools_controller: Injected controller
    user: Current authenticated user

Returns:
    V3ToolListResponse with list of available tools

### Example


```python
import flowhunt
from flowhunt.models.v3_tool_list_response import V3ToolListResponse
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
    api_instance = flowhunt.V3Api(api_client)
    workspace_id = 'workspace_id_example' # str | 
    search = 'search_example' # str | Search query for tool name, description, or category (optional)
    category = 'category_example' # str | Filter by category (optional)

    try:
        # List Tools
        api_response = api_instance.list_tools(workspace_id, search=search, category=category)
        print("The response of V3Api->list_tools:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->list_tools: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **search** | **str**| Search query for tool name, description, or category | [optional] 
 **category** | **str**| Filter by category | [optional] 

### Return type

[**V3ToolListResponse**](V3ToolListResponse.md)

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

# **migrate_flow_to_v3**
> FlowDetailResponse migrate_flow_to_v3(flow_id, workspace_id, force=force, remove_incompatible=remove_incompatible)

Migrate Flow To V3

Migrate a v2 flow to v3 engine.

This endpoint:
1. Validates that all components in the flow are v3-compatible
2. Creates a new draft version of the flow with engine_version='v3'
3. Returns the migrated flow details

Args:
    workspace_id: The workspace ID
    flow_id: The flow ID to migrate
    force: If True, skip compatibility check (dangerous!)
    remove_incompatible: If True, remove incompatible components instead of failing
    flow_v3_controller: Injected controller
    user: Current authenticated user

Returns:
    FlowDetailResponse with the migrated flow

### Example


```python
import flowhunt
from flowhunt.models.flow_detail_response import FlowDetailResponse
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
    api_instance = flowhunt.V3Api(api_client)
    flow_id = 'flow_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    force = False # bool | Skip compatibility check if True (optional) (default to False)
    remove_incompatible = False # bool | Remove incompatible components instead of failing (optional) (default to False)

    try:
        # Migrate Flow To V3
        api_response = api_instance.migrate_flow_to_v3(flow_id, workspace_id, force=force, remove_incompatible=remove_incompatible)
        print("The response of V3Api->migrate_flow_to_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->migrate_flow_to_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **force** | **bool**| Skip compatibility check if True | [optional] [default to False]
 **remove_incompatible** | **bool**| Remove incompatible components instead of failing | [optional] [default to False]

### Return type

[**FlowDetailResponse**](FlowDetailResponse.md)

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

# **poll_flow_response_v3**
> List[FlowSessionEvent] poll_flow_response_v3(from_timestamp, x_fh_session_id)

Poll Flow Response V3

Poll for flow invocation events produced since ``from_timestamp``.

### Example


```python
import flowhunt
from flowhunt.models.flow_session_event import FlowSessionEvent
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
    api_instance = flowhunt.V3Api(api_client)
    from_timestamp = 56 # int | 
    x_fh_session_id = 'x_fh_session_id_example' # str | 

    try:
        # Poll Flow Response V3
        api_response = api_instance.poll_flow_response_v3(from_timestamp, x_fh_session_id)
        print("The response of V3Api->poll_flow_response_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->poll_flow_response_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from_timestamp** | **int**|  | 
 **x_fh_session_id** | **str**|  | 

### Return type

[**List[FlowSessionEvent]**](FlowSessionEvent.md)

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

# **poll_ui_element_assistant**
> List[FlowSessionEvent] poll_ui_element_assistant(session_id, from_timestamp, workspace_id)

Poll Ui Element Assistant

Poll the UI element assistant's events after the given timestamp.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_event import FlowSessionEvent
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
    api_instance = flowhunt.V3Api(api_client)
    session_id = 'session_id_example' # str | 
    from_timestamp = 56 # int | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Poll Ui Element Assistant
        api_response = api_instance.poll_ui_element_assistant(session_id, from_timestamp, workspace_id)
        print("The response of V3Api->poll_ui_element_assistant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->poll_ui_element_assistant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **from_timestamp** | **int**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[FlowSessionEvent]**](FlowSessionEvent.md)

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

# **poll_v3_flow_assistant_response**
> List[FlowSessionEvent] poll_v3_flow_assistant_response(session_id, from_timestamp)

Poll V3 Flow Assistant Response

Poll for events after the given timestamp.

Used by client to receive streamed responses from the assistant.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_event import FlowSessionEvent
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
    api_instance = flowhunt.V3Api(api_client)
    session_id = 'session_id_example' # str | 
    from_timestamp = 56 # int | 

    try:
        # Poll V3 Flow Assistant Response
        api_response = api_instance.poll_v3_flow_assistant_response(session_id, from_timestamp)
        print("The response of V3Api->poll_v3_flow_assistant_response:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->poll_v3_flow_assistant_response: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**|  | 
 **from_timestamp** | **int**|  | 

### Return type

[**List[FlowSessionEvent]**](FlowSessionEvent.md)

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

# **resume_hook_v3**
> Completed resume_hook_v3(x_fh_session_id, flow_session_resume_hook_request)

Resume Hook V3

Resume a paused flow session from a human-in-the-loop hook.

### Example


```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.flow_session_resume_hook_request import FlowSessionResumeHookRequest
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_session_resume_hook_request = flowhunt.FlowSessionResumeHookRequest() # FlowSessionResumeHookRequest | 

    try:
        # Resume Hook V3
        api_response = api_instance.resume_hook_v3(x_fh_session_id, flow_session_resume_hook_request)
        print("The response of V3Api->resume_hook_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->resume_hook_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_session_resume_hook_request** | [**FlowSessionResumeHookRequest**](FlowSessionResumeHookRequest.md)|  | 

### Return type

[**Completed**](Completed.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_ui_element_assistant**
> FlowSessionResponse start_ui_element_assistant(workspace_id, ui_element_assistant_request)

Start Ui Element Assistant

Start writing a UI Element step's element from a description.

Returns immediately - client polls the events endpoint for the element.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_response import FlowSessionResponse
from flowhunt.models.ui_element_assistant_request import UiElementAssistantRequest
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
    api_instance = flowhunt.V3Api(api_client)
    workspace_id = 'workspace_id_example' # str | 
    ui_element_assistant_request = flowhunt.UiElementAssistantRequest() # UiElementAssistantRequest | 

    try:
        # Start Ui Element Assistant
        api_response = api_instance.start_ui_element_assistant(workspace_id, ui_element_assistant_request)
        print("The response of V3Api->start_ui_element_assistant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->start_ui_element_assistant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **ui_element_assistant_request** | [**UiElementAssistantRequest**](UiElementAssistantRequest.md)|  | 

### Return type

[**FlowSessionResponse**](FlowSessionResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_session_variables_v3**
> FlowSessionVariablesResponse update_session_variables_v3(x_fh_session_id, flow_session_variables_request)

Update Session Variables V3

Update the session's flow variables.

### Example


```python
import flowhunt
from flowhunt.models.flow_session_variables_request import FlowSessionVariablesRequest
from flowhunt.models.flow_session_variables_response import FlowSessionVariablesResponse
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    flow_session_variables_request = flowhunt.FlowSessionVariablesRequest() # FlowSessionVariablesRequest | 

    try:
        # Update Session Variables V3
        api_response = api_instance.update_session_variables_v3(x_fh_session_id, flow_session_variables_request)
        print("The response of V3Api->update_session_variables_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->update_session_variables_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **flow_session_variables_request** | [**FlowSessionVariablesRequest**](FlowSessionVariablesRequest.md)|  | 

### Return type

[**FlowSessionVariablesResponse**](FlowSessionVariablesResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_attachments_v3**
> InhouseAttachment upload_attachments_v3(x_fh_session_id, file)

Upload Attachments V3

Upload an attachment to the session.

### Example


```python
import flowhunt
from flowhunt.models.inhouse_attachment import InhouseAttachment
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
    api_instance = flowhunt.V3Api(api_client)
    x_fh_session_id = 'x_fh_session_id_example' # str | 
    file = 'file_example' # str | 

    try:
        # Upload Attachments V3
        api_response = api_instance.upload_attachments_v3(x_fh_session_id, file)
        print("The response of V3Api->upload_attachments_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->upload_attachments_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_fh_session_id** | **str**|  | 
 **file** | **str**|  | 

### Return type

[**InhouseAttachment**](InhouseAttachment.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_component**
> ComponentValidationResponse validate_component(component_id, component_validate_request)

Validate Component

Validate a V3 component configuration.

Validates that all required parameters have values and performs
any component-specific validation rules.

Args:
    component_id: The component type to validate (e.g., "OpenAILLM")
    request: Request body with template values
    flow_v3_controller: Injected controller
    user: Current authenticated user

Returns:
    ComponentValidationResponse with is_valid flag and error list

### Example


```python
import flowhunt
from flowhunt.models.component_validate_request import ComponentValidateRequest
from flowhunt.models.component_validation_response import ComponentValidationResponse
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
    api_instance = flowhunt.V3Api(api_client)
    component_id = 'component_id_example' # str | 
    component_validate_request = flowhunt.ComponentValidateRequest() # ComponentValidateRequest | 

    try:
        # Validate Component
        api_response = api_instance.validate_component(component_id, component_validate_request)
        print("The response of V3Api->validate_component:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->validate_component: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **component_id** | **str**|  | 
 **component_validate_request** | [**ComponentValidateRequest**](ComponentValidateRequest.md)|  | 

### Return type

[**ComponentValidationResponse**](ComponentValidationResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_flow**
> FlowValidationResponse validate_flow(flow_validate_request)

Validate Flow

Validate an entire V3 flow before publishing.

Validates all nodes in the flow, checking that required parameters
have values and all component configurations are valid.

Args:
    request: Request body with list of nodes to validate
    flow_v3_controller: Injected controller
    user: Current authenticated user

Returns:
    FlowValidationResponse with is_valid flag and list of errors
    including node_id and component_type for each error

### Example


```python
import flowhunt
from flowhunt.models.flow_validate_request import FlowValidateRequest
from flowhunt.models.flow_validation_response import FlowValidationResponse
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
    api_instance = flowhunt.V3Api(api_client)
    flow_validate_request = flowhunt.FlowValidateRequest() # FlowValidateRequest | 

    try:
        # Validate Flow
        api_response = api_instance.validate_flow(flow_validate_request)
        print("The response of V3Api->validate_flow:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling V3Api->validate_flow: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_validate_request** | [**FlowValidateRequest**](FlowValidateRequest.md)|  | 

### Return type

[**FlowValidationResponse**](FlowValidationResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

