# flowhunt.EmailMarketingApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_marketing_unsubscribe**](EmailMarketingApi.md#confirm_marketing_unsubscribe) | **GET** /v2/public/email-marketing/unsubscribe/{token} | Confirm Marketing Unsubscribe
[**get_marketing_consent**](EmailMarketingApi.md#get_marketing_consent) | **GET** /v2/email-marketing/consent | Get Marketing Consent
[**import_contact_list**](EmailMarketingApi.md#import_contact_list) | **POST** /v2/email-marketing/lists | Import Contact List
[**import_marketing_opt_outs**](EmailMarketingApi.md#import_marketing_opt_outs) | **POST** /v2/email-marketing/opt-outs | Import Marketing Opt Outs
[**launch_send**](EmailMarketingApi.md#launch_send) | **POST** /v2/email-marketing/sends | Launch Send
[**list_contact_lists**](EmailMarketingApi.md#list_contact_lists) | **GET** /v2/email-marketing/lists | List Contact Lists
[**list_send_deliveries**](EmailMarketingApi.md#list_send_deliveries) | **GET** /v2/email-marketing/sends/{send_id}/deliveries | List Send Deliveries
[**list_sends**](EmailMarketingApi.md#list_sends) | **GET** /v2/email-marketing/sends | List Sends
[**preview_send_audience**](EmailMarketingApi.md#preview_send_audience) | **POST** /v2/email-marketing/sends/preview | Preview Send Audience
[**set_marketing_consent**](EmailMarketingApi.md#set_marketing_consent) | **PUT** /v2/email-marketing/consent | Set Marketing Consent
[**unsubscribe_marketing**](EmailMarketingApi.md#unsubscribe_marketing) | **POST** /v2/public/email-marketing/unsubscribe/{token} | Unsubscribe Marketing


# **confirm_marketing_unsubscribe**
> str confirm_marketing_unsubscribe(token)

Confirm Marketing Unsubscribe

Render the confirm form; GET never unsubscribes.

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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    token = 'token_example' # str | 

    try:
        # Confirm Marketing Unsubscribe
        api_response = api_instance.confirm_marketing_unsubscribe(token)
        print("The response of EmailMarketingApi->confirm_marketing_unsubscribe:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->confirm_marketing_unsubscribe: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**|  | 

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

# **get_marketing_consent**
> MarketingConsentResponse get_marketing_consent()

Get Marketing Consent

Whether the caller receives FlowHunt marketing email.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.marketing_consent_response import MarketingConsentResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)

    try:
        # Get Marketing Consent
        api_response = api_instance.get_marketing_consent()
        print("The response of EmailMarketingApi->get_marketing_consent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->get_marketing_consent: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**MarketingConsentResponse**](MarketingConsentResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_contact_list**
> ContactListImportResponse import_contact_list(workspace_id, contact_list_import_request)

Import Contact List

Store pasted or uploaded addresses as a new named contact list.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.contact_list_import_request import ContactListImportRequest
from flowhunt.models.contact_list_import_response import ContactListImportResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    contact_list_import_request = flowhunt.ContactListImportRequest() # ContactListImportRequest | 

    try:
        # Import Contact List
        api_response = api_instance.import_contact_list(workspace_id, contact_list_import_request)
        print("The response of EmailMarketingApi->import_contact_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->import_contact_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **contact_list_import_request** | [**ContactListImportRequest**](ContactListImportRequest.md)|  | 

### Return type

[**ContactListImportResponse**](ContactListImportResponse.md)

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

# **import_marketing_opt_outs**
> OptOutImportResponse import_marketing_opt_outs(workspace_id, address_list_request)

Import Marketing Opt Outs

Mark pasted addresses as unsubscribed from this workspace's marketing.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.address_list_request import AddressListRequest
from flowhunt.models.opt_out_import_response import OptOutImportResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    address_list_request = flowhunt.AddressListRequest() # AddressListRequest | 

    try:
        # Import Marketing Opt Outs
        api_response = api_instance.import_marketing_opt_outs(workspace_id, address_list_request)
        print("The response of EmailMarketingApi->import_marketing_opt_outs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->import_marketing_opt_outs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **address_list_request** | [**AddressListRequest**](AddressListRequest.md)|  | 

### Return type

[**OptOutImportResponse**](OptOutImportResponse.md)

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

# **launch_send**
> SendLaunchResponse launch_send(workspace_id, send_launch_request)

Launch Send

Queue a send to its audience; the emails go out in the background.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.send_launch_request import SendLaunchRequest
from flowhunt.models.send_launch_response import SendLaunchResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    send_launch_request = flowhunt.SendLaunchRequest() # SendLaunchRequest | 

    try:
        # Launch Send
        api_response = api_instance.launch_send(workspace_id, send_launch_request)
        print("The response of EmailMarketingApi->launch_send:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->launch_send: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **send_launch_request** | [**SendLaunchRequest**](SendLaunchRequest.md)|  | 

### Return type

[**SendLaunchResponse**](SendLaunchResponse.md)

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

# **list_contact_lists**
> List[ContactListResponse] list_contact_lists(workspace_id)

List Contact Lists

Every contact list of the workspace, newest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.contact_list_response import ContactListResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Contact Lists
        api_response = api_instance.list_contact_lists(workspace_id)
        print("The response of EmailMarketingApi->list_contact_lists:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->list_contact_lists: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[ContactListResponse]**](ContactListResponse.md)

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

# **list_send_deliveries**
> List[SendDeliveryResponse] list_send_deliveries(send_id, workspace_id)

List Send Deliveries

One send's recipients and how each email ended.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.send_delivery_response import SendDeliveryResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    send_id = 'send_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Send Deliveries
        api_response = api_instance.list_send_deliveries(send_id, workspace_id)
        print("The response of EmailMarketingApi->list_send_deliveries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->list_send_deliveries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **send_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[SendDeliveryResponse]**](SendDeliveryResponse.md)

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

# **list_sends**
> List[SendSummaryResponse] list_sends(workspace_id)

List Sends

The newest sends first, with their deliveries counted by status.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.send_summary_response import SendSummaryResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Sends
        api_response = api_instance.list_sends(workspace_id)
        print("The response of EmailMarketingApi->list_sends:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->list_sends: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[SendSummaryResponse]**](SendSummaryResponse.md)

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

# **preview_send_audience**
> SendAudienceResponse preview_send_audience(workspace_id, send_audience_preview_request)

Preview Send Audience

Who a send would reach and who it would leave out. Writes nothing.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.send_audience_preview_request import SendAudiencePreviewRequest
from flowhunt.models.send_audience_response import SendAudienceResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    send_audience_preview_request = flowhunt.SendAudiencePreviewRequest() # SendAudiencePreviewRequest | 

    try:
        # Preview Send Audience
        api_response = api_instance.preview_send_audience(workspace_id, send_audience_preview_request)
        print("The response of EmailMarketingApi->preview_send_audience:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->preview_send_audience: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **send_audience_preview_request** | [**SendAudiencePreviewRequest**](SendAudiencePreviewRequest.md)|  | 

### Return type

[**SendAudienceResponse**](SendAudienceResponse.md)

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

# **set_marketing_consent**
> MarketingConsentResponse set_marketing_consent(marketing_consent_request)

Set Marketing Consent

Opt the caller in or out of FlowHunt marketing email.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.marketing_consent_request import MarketingConsentRequest
from flowhunt.models.marketing_consent_response import MarketingConsentResponse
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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    marketing_consent_request = flowhunt.MarketingConsentRequest() # MarketingConsentRequest | 

    try:
        # Set Marketing Consent
        api_response = api_instance.set_marketing_consent(marketing_consent_request)
        print("The response of EmailMarketingApi->set_marketing_consent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->set_marketing_consent: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketing_consent_request** | [**MarketingConsentRequest**](MarketingConsentRequest.md)|  | 

### Return type

[**MarketingConsentResponse**](MarketingConsentResponse.md)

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

# **unsubscribe_marketing**
> str unsubscribe_marketing(token)

Unsubscribe Marketing

Unsubscribe the token's contact (confirm form or one-click POST).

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
    api_instance = flowhunt.EmailMarketingApi(api_client)
    token = 'token_example' # str | 

    try:
        # Unsubscribe Marketing
        api_response = api_instance.unsubscribe_marketing(token)
        print("The response of EmailMarketingApi->unsubscribe_marketing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMarketingApi->unsubscribe_marketing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**|  | 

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

