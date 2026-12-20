# flowhunt.FlowWebhooksApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**execute_third_party_webhook**](FlowWebhooksApi.md#execute_third_party_webhook) | **POST** /v2/flows/webhooks/third_party_integrations/{trigger_type} | Execute Third Party Webhook
[**execute_webhook**](FlowWebhooksApi.md#execute_webhook) | **POST** /v2/flows/webhooks/{chatbot_id} | Execute Webhook
[**execute_webhook_from_flow**](FlowWebhooksApi.md#execute_webhook_from_flow) | **POST** /v2/flows/webhooks/from_flow/{flow_id} | Execute Webhook From Flow
[**execute_webhook_trigger_get**](FlowWebhooksApi.md#execute_webhook_trigger_get) | **GET** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Get
[**execute_webhook_trigger_post**](FlowWebhooksApi.md#execute_webhook_trigger_post) | **POST** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Post
[**get_installation_metadata**](FlowWebhooksApi.md#get_installation_metadata) | **GET** /v2/flows/webhooks/third_party_integrations/installation_metadata | Get Installation Metadata
[**list_webhook_trigger_urls**](FlowWebhooksApi.md#list_webhook_trigger_urls) | **GET** /v2/flows/webhooks/trigger_urls/{flow_id} | List Webhook Trigger Urls
[**rotate_webhook_trigger_url**](FlowWebhooksApi.md#rotate_webhook_trigger_url) | **POST** /v2/flows/webhooks/trigger_urls/{flow_id}/rotate | Rotate Webhook Trigger Url


# **execute_third_party_webhook**
> object execute_third_party_webhook(trigger_type)

Execute Third Party Webhook

### Example


```python
import flowhunt
from flowhunt.models.trigger_type import TriggerType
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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    trigger_type = flowhunt.TriggerType() # TriggerType | 

    try:
        # Execute Third Party Webhook
        api_response = api_instance.execute_third_party_webhook(trigger_type)
        print("The response of FlowWebhooksApi->execute_third_party_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->execute_third_party_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **trigger_type** | [**TriggerType**](.md)|  | 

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

# **execute_webhook**
> FlowSessionInvocationResponse execute_webhook(chatbot_id, workspace_id, trigger_type)

Execute Webhook

### Example


```python
import flowhunt
from flowhunt.models.flow_session_invocation_response import FlowSessionInvocationResponse
from flowhunt.models.trigger_type import TriggerType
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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    chatbot_id = 'chatbot_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    trigger_type = flowhunt.TriggerType() # TriggerType | 

    try:
        # Execute Webhook
        api_response = api_instance.execute_webhook(chatbot_id, workspace_id, trigger_type)
        print("The response of FlowWebhooksApi->execute_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->execute_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chatbot_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **trigger_type** | [**TriggerType**](.md)|  | 

### Return type

[**FlowSessionInvocationResponse**](FlowSessionInvocationResponse.md)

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

# **execute_webhook_from_flow**
> FlowSessionInvocationResponse execute_webhook_from_flow(flow_id, workspace_id, trigger_type)

Execute Webhook From Flow

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.flow_session_invocation_response import FlowSessionInvocationResponse
from flowhunt.models.trigger_type import TriggerType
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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    flow_id = 'flow_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    trigger_type = flowhunt.TriggerType() # TriggerType | 

    try:
        # Execute Webhook From Flow
        api_response = api_instance.execute_webhook_from_flow(flow_id, workspace_id, trigger_type)
        print("The response of FlowWebhooksApi->execute_webhook_from_flow:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->execute_webhook_from_flow: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **trigger_type** | [**TriggerType**](.md)|  | 

### Return type

[**FlowSessionInvocationResponse**](FlowSessionInvocationResponse.md)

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

# **execute_webhook_trigger_get**
> object execute_webhook_trigger_get(webhook_id, workspace_id)

Execute Webhook Trigger Get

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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    webhook_id = 'webhook_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Execute Webhook Trigger Get
        api_response = api_instance.execute_webhook_trigger_get(webhook_id, workspace_id)
        print("The response of FlowWebhooksApi->execute_webhook_trigger_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->execute_webhook_trigger_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**|  | 
 **workspace_id** | **str**|  | 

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

# **execute_webhook_trigger_post**
> object execute_webhook_trigger_post(webhook_id, workspace_id)

Execute Webhook Trigger Post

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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    webhook_id = 'webhook_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Execute Webhook Trigger Post
        api_response = api_instance.execute_webhook_trigger_post(webhook_id, workspace_id)
        print("The response of FlowWebhooksApi->execute_webhook_trigger_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->execute_webhook_trigger_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**|  | 
 **workspace_id** | **str**|  | 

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

# **get_installation_metadata**
> Dict[str, object] get_installation_metadata(workspace_id, flow_id, app_id, trigger_type)

Get Installation Metadata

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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    flow_id = 'flow_id_example' # str | 
    app_id = 'app_id_example' # str | 
    trigger_type = 'trigger_type_example' # str | 

    try:
        # Get Installation Metadata
        api_response = api_instance.get_installation_metadata(workspace_id, flow_id, app_id, trigger_type)
        print("The response of FlowWebhooksApi->get_installation_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->get_installation_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **flow_id** | **str**|  | 
 **app_id** | **str**|  | 
 **trigger_type** | **str**|  | 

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

# **list_webhook_trigger_urls**
> List[WebhookTriggerUrlResponse] list_webhook_trigger_urls(flow_id, workspace_id)

List Webhook Trigger Urls

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.webhook_trigger_url_response import WebhookTriggerUrlResponse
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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    flow_id = 'flow_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Webhook Trigger Urls
        api_response = api_instance.list_webhook_trigger_urls(flow_id, workspace_id)
        print("The response of FlowWebhooksApi->list_webhook_trigger_urls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->list_webhook_trigger_urls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[WebhookTriggerUrlResponse]**](WebhookTriggerUrlResponse.md)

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

# **rotate_webhook_trigger_url**
> WebhookTriggerUrlResponse rotate_webhook_trigger_url(flow_id, workspace_id, webhook_trigger_rotate_request)

Rotate Webhook Trigger Url

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.webhook_trigger_rotate_request import WebhookTriggerRotateRequest
from flowhunt.models.webhook_trigger_url_response import WebhookTriggerUrlResponse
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
    api_instance = flowhunt.FlowWebhooksApi(api_client)
    flow_id = 'flow_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    webhook_trigger_rotate_request = flowhunt.WebhookTriggerRotateRequest() # WebhookTriggerRotateRequest | 

    try:
        # Rotate Webhook Trigger Url
        api_response = api_instance.rotate_webhook_trigger_url(flow_id, workspace_id, webhook_trigger_rotate_request)
        print("The response of FlowWebhooksApi->rotate_webhook_trigger_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FlowWebhooksApi->rotate_webhook_trigger_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flow_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **webhook_trigger_rotate_request** | [**WebhookTriggerRotateRequest**](WebhookTriggerRotateRequest.md)|  | 

### Return type

[**WebhookTriggerUrlResponse**](WebhookTriggerUrlResponse.md)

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

