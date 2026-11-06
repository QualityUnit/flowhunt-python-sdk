# flowhunt.NotificationSettingsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_notification_settings**](NotificationSettingsApi.md#get_notification_settings) | **GET** /v2/settings/notifications | Get Notification Settings
[**list_notification_deliveries**](NotificationSettingsApi.md#list_notification_deliveries) | **GET** /v2/settings/notification/deliveries | List Notification Deliveries
[**render_notification_delivery**](NotificationSettingsApi.md#render_notification_delivery) | **GET** /v2/settings/notification/deliveries/{delivery_id}/html | Render Notification Delivery
[**update_notification_settings**](NotificationSettingsApi.md#update_notification_settings) | **PUT** /v2/settings/notifications | Update Notification Settings


# **get_notification_settings**
> NotificationSettingsResponse get_notification_settings(workspace_id)

Get Notification Settings

Get notification settings for the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.notification_settings_response import NotificationSettingsResponse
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
    api_instance = flowhunt.NotificationSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Notification Settings
        api_response = api_instance.get_notification_settings(workspace_id)
        print("The response of NotificationSettingsApi->get_notification_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationSettingsApi->get_notification_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**NotificationSettingsResponse**](NotificationSettingsResponse.md)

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

# **list_notification_deliveries**
> NotificationDeliveriesResponse list_notification_deliveries(workspace_id, page=page, page_size=page_size)

List Notification Deliveries

Return the authenticated user's notification delivery history.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.notification_deliveries_response import NotificationDeliveriesResponse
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
    api_instance = flowhunt.NotificationSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    page = 1 # int |  (optional) (default to 1)
    page_size = 20 # int |  (optional) (default to 20)

    try:
        # List Notification Deliveries
        api_response = api_instance.list_notification_deliveries(workspace_id, page=page, page_size=page_size)
        print("The response of NotificationSettingsApi->list_notification_deliveries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationSettingsApi->list_notification_deliveries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 20]

### Return type

[**NotificationDeliveriesResponse**](NotificationDeliveriesResponse.md)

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

# **render_notification_delivery**
> NotificationDeliveryHtmlResponse render_notification_delivery(delivery_id, workspace_id)

Render Notification Delivery

Rebuild one notification delivery for its authenticated recipient.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.notification_delivery_html_response import NotificationDeliveryHtmlResponse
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
    api_instance = flowhunt.NotificationSettingsApi(api_client)
    delivery_id = 'delivery_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Render Notification Delivery
        api_response = api_instance.render_notification_delivery(delivery_id, workspace_id)
        print("The response of NotificationSettingsApi->render_notification_delivery:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationSettingsApi->render_notification_delivery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delivery_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**NotificationDeliveryHtmlResponse**](NotificationDeliveryHtmlResponse.md)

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

# **update_notification_settings**
> NotificationSettingsResponse update_notification_settings(workspace_id, notification_settings_update_request)

Update Notification Settings

Update notification frequency, opt-outs, and recipients.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.notification_settings_response import NotificationSettingsResponse
from flowhunt.models.notification_settings_update_request import NotificationSettingsUpdateRequest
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
    api_instance = flowhunt.NotificationSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    notification_settings_update_request = flowhunt.NotificationSettingsUpdateRequest() # NotificationSettingsUpdateRequest | 

    try:
        # Update Notification Settings
        api_response = api_instance.update_notification_settings(workspace_id, notification_settings_update_request)
        print("The response of NotificationSettingsApi->update_notification_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationSettingsApi->update_notification_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **notification_settings_update_request** | [**NotificationSettingsUpdateRequest**](NotificationSettingsUpdateRequest.md)|  | 

### Return type

[**NotificationSettingsResponse**](NotificationSettingsResponse.md)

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

