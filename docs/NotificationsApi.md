# flowhunt.NotificationsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_notification_queue_for_workspace**](NotificationsApi.md#cancel_notification_queue_for_workspace) | **DELETE** /v2/notifications/queue/workspaces/{target_workspace_id} | Cancel Notification Queue For Workspace
[**create_sequence_step**](NotificationsApi.md#create_sequence_step) | **POST** /v2/notifications/marketing/sequence/steps | Create Sequence Step
[**delete_notification_delivery**](NotificationsApi.md#delete_notification_delivery) | **DELETE** /v2/notifications/queue/history/{delivery_id} | Delete Notification Delivery
[**delete_sequence_step**](NotificationsApi.md#delete_sequence_step) | **DELETE** /v2/notifications/marketing/sequence/steps/{step_id} | Delete Sequence Step
[**get_digest_trophy**](NotificationsApi.md#get_digest_trophy) | **GET** /v2/public/notifications/digest-trophy.png | Get Digest Trophy
[**get_marketing_access**](NotificationsApi.md#get_marketing_access) | **GET** /v2/notifications/marketing/access | Get Marketing Access
[**list_notification_delivery_history**](NotificationsApi.md#list_notification_delivery_history) | **GET** /v2/notifications/queue/history | List Notification Delivery History
[**list_notification_delivery_history_daily**](NotificationsApi.md#list_notification_delivery_history_daily) | **GET** /v2/notifications/queue/history/daily | List Notification Delivery History Daily
[**list_notification_queue_recipients**](NotificationsApi.md#list_notification_queue_recipients) | **GET** /v2/notifications/queue/workspaces/{target_workspace_id}/recipients | List Notification Queue Recipients
[**list_sequence_steps**](NotificationsApi.md#list_sequence_steps) | **GET** /v2/notifications/marketing/sequence/steps | List Sequence Steps
[**preview_notification_email**](NotificationsApi.md#preview_notification_email) | **POST** /v2/notifications/queue/preview | Preview Notification Email
[**render_campaign_draft**](NotificationsApi.md#render_campaign_draft) | **POST** /v2/notifications/marketing/render | Render Campaign Draft
[**render_notification_delivery_history_email**](NotificationsApi.md#render_notification_delivery_history_email) | **GET** /v2/notifications/queue/history/{delivery_id}/email | Render Notification Delivery History Email
[**search_users_for_marketing**](NotificationsApi.md#search_users_for_marketing) | **GET** /v2/notifications/search/users | Search Users For Marketing
[**search_workspaces_for_marketing**](NotificationsApi.md#search_workspaces_for_marketing) | **GET** /v2/notifications/search/workspaces | Search Workspaces For Marketing
[**send_marketing_test_email**](NotificationsApi.md#send_marketing_test_email) | **POST** /v2/notifications/marketing/send-test | Send Marketing Test Email
[**summarize_notification_queue**](NotificationsApi.md#summarize_notification_queue) | **GET** /v2/notifications/queue/workspaces | Summarize Notification Queue
[**update_sequence_step**](NotificationsApi.md#update_sequence_step) | **PUT** /v2/notifications/marketing/sequence/steps/{step_id} | Update Sequence Step


# **cancel_notification_queue_for_workspace**
> QueueCancelledResponse cancel_notification_queue_for_workspace(target_workspace_id, workspace_id)

Cancel Notification Queue For Workspace

Cancel everything queued for one workspace, so none of it is sent.

``target_workspace_id`` is the workspace being cancelled; ``workspace_id``
stays the caller's own context, as on every sibling route.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.queue_cancelled_response import QueueCancelledResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    target_workspace_id = 'target_workspace_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Cancel Notification Queue For Workspace
        api_response = api_instance.cancel_notification_queue_for_workspace(target_workspace_id, workspace_id)
        print("The response of NotificationsApi->cancel_notification_queue_for_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->cancel_notification_queue_for_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **target_workspace_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**QueueCancelledResponse**](QueueCancelledResponse.md)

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

# **create_sequence_step**
> SequenceStepResponse create_sequence_step(workspace_id, sequence_step_request)

Create Sequence Step

Add one email to the sign-up sequence.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.sequence_step_request import SequenceStepRequest
from flowhunt.models.sequence_step_response import SequenceStepResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    sequence_step_request = flowhunt.SequenceStepRequest() # SequenceStepRequest | 

    try:
        # Create Sequence Step
        api_response = api_instance.create_sequence_step(workspace_id, sequence_step_request)
        print("The response of NotificationsApi->create_sequence_step:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_sequence_step: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **sequence_step_request** | [**SequenceStepRequest**](SequenceStepRequest.md)|  | 

### Return type

[**SequenceStepResponse**](SequenceStepResponse.md)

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

# **delete_notification_delivery**
> delete_notification_delivery(delivery_id, workspace_id)

Delete Notification Delivery

Remove one row from the delivery history.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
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
    api_instance = flowhunt.NotificationsApi(api_client)
    delivery_id = 'delivery_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Notification Delivery
        api_instance.delete_notification_delivery(delivery_id, workspace_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_notification_delivery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delivery_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_sequence_step**
> delete_sequence_step(step_id, workspace_id)

Delete Sequence Step

Remove one email from the sign-up sequence.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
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
    api_instance = flowhunt.NotificationsApi(api_client)
    step_id = 'step_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Sequence Step
        api_instance.delete_sequence_step(step_id, workspace_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_sequence_step: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **step_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_digest_trophy**
> get_digest_trophy(d, s, n=n)

Get Digest Trophy

Serve the signed trophy PNG for a digest's domain list.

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
    api_instance = flowhunt.NotificationsApi(api_client)
    d = 'd_example' # str | 
    s = 's_example' # str | 
    n = 'n_example' # str |  (optional)

    try:
        # Get Digest Trophy
        api_instance.get_digest_trophy(d, s, n=n)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_digest_trophy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **d** | **str**|  | 
 **s** | **str**|  | 
 **n** | **str**|  | [optional] 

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

# **get_marketing_access**
> MarketingAccessResponse get_marketing_access(workspace_id)

Get Marketing Access

Whether the caller may use the Email Marketing console.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.marketing_access_response import MarketingAccessResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Marketing Access
        api_response = api_instance.get_marketing_access(workspace_id)
        print("The response of NotificationsApi->get_marketing_access:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_marketing_access: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**MarketingAccessResponse**](MarketingAccessResponse.md)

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

# **list_notification_delivery_history**
> List[DeliveryHistoryResponse] list_notification_delivery_history(workspace_id, search=search, target_workspace_id=target_workspace_id, status=status)

List Notification Delivery History

What the dispatcher did lately — sends, failures and suppressions.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.delivery_history_response import DeliveryHistoryResponse
from flowhunt.models.notification_delivery_status import NotificationDeliveryStatus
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    search = 'search_example' # str |  (optional)
    target_workspace_id = 'target_workspace_id_example' # str |  (optional)
    status = flowhunt.NotificationDeliveryStatus() # NotificationDeliveryStatus |  (optional)

    try:
        # List Notification Delivery History
        api_response = api_instance.list_notification_delivery_history(workspace_id, search=search, target_workspace_id=target_workspace_id, status=status)
        print("The response of NotificationsApi->list_notification_delivery_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_notification_delivery_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **search** | **str**|  | [optional] 
 **target_workspace_id** | **str**|  | [optional] 
 **status** | [**NotificationDeliveryStatus**](.md)|  | [optional] 

### Return type

[**List[DeliveryHistoryResponse]**](DeliveryHistoryResponse.md)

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

# **list_notification_delivery_history_daily**
> List[DeliveryDailyCountResponse] list_notification_delivery_history_daily(workspace_id, search=search, target_workspace_id=target_workspace_id)

List Notification Delivery History Daily

Dispatch outcomes per day over the retention window, for the chart.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.delivery_daily_count_response import DeliveryDailyCountResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    search = 'search_example' # str |  (optional)
    target_workspace_id = 'target_workspace_id_example' # str |  (optional)

    try:
        # List Notification Delivery History Daily
        api_response = api_instance.list_notification_delivery_history_daily(workspace_id, search=search, target_workspace_id=target_workspace_id)
        print("The response of NotificationsApi->list_notification_delivery_history_daily:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_notification_delivery_history_daily: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **search** | **str**|  | [optional] 
 **target_workspace_id** | **str**|  | [optional] 

### Return type

[**List[DeliveryDailyCountResponse]**](DeliveryDailyCountResponse.md)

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

# **list_notification_queue_recipients**
> List[QueueRecipientResponse] list_notification_queue_recipients(target_workspace_id, workspace_id)

List Notification Queue Recipients

The pending recipients behind one queue row, with each one's next send.

``target_workspace_id`` is the workspace being expanded; ``workspace_id``
stays the caller's own context, as on every sibling route.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.queue_recipient_response import QueueRecipientResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    target_workspace_id = 'target_workspace_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Notification Queue Recipients
        api_response = api_instance.list_notification_queue_recipients(target_workspace_id, workspace_id)
        print("The response of NotificationsApi->list_notification_queue_recipients:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_notification_queue_recipients: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **target_workspace_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[QueueRecipientResponse]**](QueueRecipientResponse.md)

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

# **list_sequence_steps**
> List[SequenceStepResponse] list_sequence_steps(workspace_id)

List Sequence Steps

The sign-up sequence, earliest day first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.sequence_step_response import SequenceStepResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Sequence Steps
        api_response = api_instance.list_sequence_steps(workspace_id)
        print("The response of NotificationsApi->list_sequence_steps:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_sequence_steps: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[SequenceStepResponse]**](SequenceStepResponse.md)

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

# **preview_notification_email**
> EmailPreviewResponse preview_notification_email(workspace_id, marketing_audience_request)

Preview Notification Email

Render the email a target would receive right now, without sending it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.email_preview_response import EmailPreviewResponse
from flowhunt.models.marketing_audience_request import MarketingAudienceRequest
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    marketing_audience_request = flowhunt.MarketingAudienceRequest() # MarketingAudienceRequest | 

    try:
        # Preview Notification Email
        api_response = api_instance.preview_notification_email(workspace_id, marketing_audience_request)
        print("The response of NotificationsApi->preview_notification_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->preview_notification_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **marketing_audience_request** | [**MarketingAudienceRequest**](MarketingAudienceRequest.md)|  | 

### Return type

[**EmailPreviewResponse**](EmailPreviewResponse.md)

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

# **render_campaign_draft**
> CampaignRenderResponse render_campaign_draft(workspace_id, campaign_render_request)

Render Campaign Draft

Render an unqueued draft. Nothing is queued, sent or stored.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.campaign_render_request import CampaignRenderRequest
from flowhunt.models.campaign_render_response import CampaignRenderResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    campaign_render_request = flowhunt.CampaignRenderRequest() # CampaignRenderRequest | 

    try:
        # Render Campaign Draft
        api_response = api_instance.render_campaign_draft(workspace_id, campaign_render_request)
        print("The response of NotificationsApi->render_campaign_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->render_campaign_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **campaign_render_request** | [**CampaignRenderRequest**](CampaignRenderRequest.md)|  | 

### Return type

[**CampaignRenderResponse**](CampaignRenderResponse.md)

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

# **render_notification_delivery_history_email**
> EmailPreviewResponse render_notification_delivery_history_email(delivery_id, workspace_id)

Render Notification Delivery History Email

Rebuild exactly the email one past delivery sent, for the console.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.email_preview_response import EmailPreviewResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    delivery_id = 'delivery_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Render Notification Delivery History Email
        api_response = api_instance.render_notification_delivery_history_email(delivery_id, workspace_id)
        print("The response of NotificationsApi->render_notification_delivery_history_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->render_notification_delivery_history_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delivery_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**EmailPreviewResponse**](EmailPreviewResponse.md)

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

# **search_users_for_marketing**
> List[UserSearchResultResponse] search_users_for_marketing(workspace_id, term=term)

Search Users For Marketing

Typeahead over users, by email or name. Admin-gated: exposes emails.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.user_search_result_response import UserSearchResultResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    term = '' # str |  (optional) (default to '')

    try:
        # Search Users For Marketing
        api_response = api_instance.search_users_for_marketing(workspace_id, term=term)
        print("The response of NotificationsApi->search_users_for_marketing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->search_users_for_marketing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **term** | **str**|  | [optional] [default to &#39;&#39;]

### Return type

[**List[UserSearchResultResponse]**](UserSearchResultResponse.md)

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

# **search_workspaces_for_marketing**
> List[WorkspaceOptionResponse] search_workspaces_for_marketing(workspace_id, term=term)

Search Workspaces For Marketing

Typeahead over workspaces, by name or owner email.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.workspace_option_response import WorkspaceOptionResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    term = '' # str |  (optional) (default to '')

    try:
        # Search Workspaces For Marketing
        api_response = api_instance.search_workspaces_for_marketing(workspace_id, term=term)
        print("The response of NotificationsApi->search_workspaces_for_marketing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->search_workspaces_for_marketing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **term** | **str**|  | [optional] [default to &#39;&#39;]

### Return type

[**List[WorkspaceOptionResponse]**](WorkspaceOptionResponse.md)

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

# **send_marketing_test_email**
> send_marketing_test_email(workspace_id, marketing_test_send_request)

Send Marketing Test Email

Email a composed message to one test address and nobody else.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.marketing_test_send_request import MarketingTestSendRequest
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    marketing_test_send_request = flowhunt.MarketingTestSendRequest() # MarketingTestSendRequest | 

    try:
        # Send Marketing Test Email
        api_instance.send_marketing_test_email(workspace_id, marketing_test_send_request)
    except Exception as e:
        print("Exception when calling NotificationsApi->send_marketing_test_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **marketing_test_send_request** | [**MarketingTestSendRequest**](MarketingTestSendRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **summarize_notification_queue**
> List[WorkspaceQueueSummaryResponse] summarize_notification_queue(workspace_id, search=search)

Summarize Notification Queue

The queue grouped by workspace, searchable by name or owner email.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.workspace_queue_summary_response import WorkspaceQueueSummaryResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    search = 'search_example' # str |  (optional)

    try:
        # Summarize Notification Queue
        api_response = api_instance.summarize_notification_queue(workspace_id, search=search)
        print("The response of NotificationsApi->summarize_notification_queue:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->summarize_notification_queue: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **search** | **str**|  | [optional] 

### Return type

[**List[WorkspaceQueueSummaryResponse]**](WorkspaceQueueSummaryResponse.md)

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

# **update_sequence_step**
> SequenceStepResponse update_sequence_step(step_id, workspace_id, sequence_step_request)

Update Sequence Step

Change the day or content of one sign-up sequence email.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.sequence_step_request import SequenceStepRequest
from flowhunt.models.sequence_step_response import SequenceStepResponse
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
    api_instance = flowhunt.NotificationsApi(api_client)
    step_id = 'step_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    sequence_step_request = flowhunt.SequenceStepRequest() # SequenceStepRequest | 

    try:
        # Update Sequence Step
        api_response = api_instance.update_sequence_step(step_id, workspace_id, sequence_step_request)
        print("The response of NotificationsApi->update_sequence_step:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_sequence_step: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **step_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **sequence_step_request** | [**SequenceStepRequest**](SequenceStepRequest.md)|  | 

### Return type

[**SequenceStepResponse**](SequenceStepResponse.md)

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

