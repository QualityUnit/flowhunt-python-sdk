# flowhunt.ZendeskChannelApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**messaging_webhook**](ZendeskChannelApi.md#messaging_webhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
[**messaging_webhook_head**](ZendeskChannelApi.md#messaging_webhook_head) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head


# **messaging_webhook**
> object messaging_webhook()

Messaging Webhook

Zendesk Sunshine Conversations (Messaging API) webhook endpoint.

Receives webhook events from the Sunshine Conversations API:
- conversation:message -- agent replies to escalated conversations
- switchboard:passControl -- control handed back to our bot
- switchboard:releaseControl -- agent releases control

Agent messages are routed back to the originating FlowHunt session
via the ZendeskAgentReply trigger.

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
    api_instance = flowhunt.ZendeskChannelApi(api_client)

    try:
        # Messaging Webhook
        api_response = api_instance.messaging_webhook()
        print("The response of ZendeskChannelApi->messaging_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ZendeskChannelApi->messaging_webhook: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **messaging_webhook_head**
> object messaging_webhook_head()

Messaging Webhook Head

Health check endpoint for Zendesk webhook registration.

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
    api_instance = flowhunt.ZendeskChannelApi(api_client)

    try:
        # Messaging Webhook Head
        api_response = api_instance.messaging_webhook_head()
        print("The response of ZendeskChannelApi->messaging_webhook_head:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ZendeskChannelApi->messaging_webhook_head: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

