# flowhunt.AmICitedDataChatApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_amicited_data_chat**](AmICitedDataChatApi.md#cancel_amicited_data_chat) | **POST** /v2/amicited/data-chat/{session_id}/cancel | Cancel Amicited Data Chat
[**list_amicited_data_chat_sessions**](AmICitedDataChatApi.md#list_amicited_data_chat_sessions) | **GET** /v2/amicited/data-chat/sessions | List Amicited Data Chat Sessions
[**poll_amicited_data_chat**](AmICitedDataChatApi.md#poll_amicited_data_chat) | **POST** /v2/amicited/data-chat/{session_id}/events/{from_timestamp} | Poll Amicited Data Chat
[**start_amicited_data_chat**](AmICitedDataChatApi.md#start_amicited_data_chat) | **POST** /v2/amicited/data-chat | Start Amicited Data Chat


# **cancel_amicited_data_chat**
> Completed cancel_amicited_data_chat(session_id, workspace_id)

Cancel Amicited Data Chat

Stop the turn running in this session.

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
    api_instance = flowhunt.AmICitedDataChatApi(api_client)
    session_id = 'session_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Cancel Amicited Data Chat
        api_response = api_instance.cancel_amicited_data_chat(session_id, workspace_id)
        print("The response of AmICitedDataChatApi->cancel_amicited_data_chat:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDataChatApi->cancel_amicited_data_chat: %s\n" % e)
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

# **list_amicited_data_chat_sessions**
> List[AmICitedDataChatSessionResponse] list_amicited_data_chat_sessions(workspace_id)

List Amicited Data Chat Sessions

Return the signed-in user's recent reports-chat conversations.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_data_chat_session_response import AmICitedDataChatSessionResponse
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
    api_instance = flowhunt.AmICitedDataChatApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Data Chat Sessions
        api_response = api_instance.list_amicited_data_chat_sessions(workspace_id)
        print("The response of AmICitedDataChatApi->list_amicited_data_chat_sessions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDataChatApi->list_amicited_data_chat_sessions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[AmICitedDataChatSessionResponse]**](AmICitedDataChatSessionResponse.md)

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

# **poll_amicited_data_chat**
> List[FlowSessionEvent] poll_amicited_data_chat(session_id, from_timestamp, workspace_id)

Poll Amicited Data Chat

Return this session's events published since ``from_timestamp``.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedDataChatApi(api_client)
    session_id = 'session_id_example' # str | 
    from_timestamp = 56 # int | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Poll Amicited Data Chat
        api_response = api_instance.poll_amicited_data_chat(session_id, from_timestamp, workspace_id)
        print("The response of AmICitedDataChatApi->poll_amicited_data_chat:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDataChatApi->poll_amicited_data_chat: %s\n" % e)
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

# **start_amicited_data_chat**
> ChatStartResponse start_amicited_data_chat(workspace_id, am_i_cited_data_chat_request)

Start Amicited Data Chat

Ask one question about this workspace's reports.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_data_chat_request import AmICitedDataChatRequest
from flowhunt.models.chat_start_response import ChatStartResponse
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
    api_instance = flowhunt.AmICitedDataChatApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_data_chat_request = flowhunt.AmICitedDataChatRequest() # AmICitedDataChatRequest | 

    try:
        # Start Amicited Data Chat
        api_response = api_instance.start_amicited_data_chat(workspace_id, am_i_cited_data_chat_request)
        print("The response of AmICitedDataChatApi->start_amicited_data_chat:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDataChatApi->start_amicited_data_chat: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_data_chat_request** | [**AmICitedDataChatRequest**](AmICitedDataChatRequest.md)|  | 

### Return type

[**ChatStartResponse**](ChatStartResponse.md)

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

