# flowhunt.AmICitedPublicStatusApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_status_page_subscription**](AmICitedPublicStatusApi.md#confirm_status_page_subscription) | **GET** /v2/public/amicited/status/confirm/{confirm_token} | Confirm Status Page Subscription
[**get_public_status_page**](AmICitedPublicStatusApi.md#get_public_status_page) | **GET** /v2/public/amicited/status/{slug} | Get Public Status Page
[**subscribe_public_status_page**](AmICitedPublicStatusApi.md#subscribe_public_status_page) | **POST** /v2/public/amicited/status/{slug}/subscribe | Subscribe Public Status Page
[**unsubscribe_status_page_confirm**](AmICitedPublicStatusApi.md#unsubscribe_status_page_confirm) | **GET** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Confirm
[**unsubscribe_status_page_subscription**](AmICitedPublicStatusApi.md#unsubscribe_status_page_subscription) | **POST** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Subscription


# **confirm_status_page_subscription**
> str confirm_status_page_subscription(confirm_token)

Confirm Status Page Subscription

Confirm an email subscription from the email link.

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
    api_instance = flowhunt.AmICitedPublicStatusApi(api_client)
    confirm_token = 'confirm_token_example' # str | 

    try:
        # Confirm Status Page Subscription
        api_response = api_instance.confirm_status_page_subscription(confirm_token)
        print("The response of AmICitedPublicStatusApi->confirm_status_page_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPublicStatusApi->confirm_status_page_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **confirm_token** | **str**|  | 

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

# **get_public_status_page**
> PublicStatusPageResponse get_public_status_page(slug)

Get Public Status Page

Return a published public status page.

Cacheable by browsers and CDNs for the same window the server caches the
payload in Redis, so a spike of viewers during an outage collapses onto a
few origin reads. ``stale-while-revalidate`` lets a CDN serve the last good
copy while it refreshes, keeping the page up even if the origin is slow.

### Example


```python
import flowhunt
from flowhunt.models.public_status_page_response import PublicStatusPageResponse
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
    api_instance = flowhunt.AmICitedPublicStatusApi(api_client)
    slug = 'slug_example' # str | 

    try:
        # Get Public Status Page
        api_response = api_instance.get_public_status_page(slug)
        print("The response of AmICitedPublicStatusApi->get_public_status_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPublicStatusApi->get_public_status_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **str**|  | 

### Return type

[**PublicStatusPageResponse**](PublicStatusPageResponse.md)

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

# **subscribe_public_status_page**
> PublicStatusSubscribeResponse subscribe_public_status_page(slug, public_status_subscribe_request)

Subscribe Public Status Page

Subscribe an email to status-page incident updates.

### Example


```python
import flowhunt
from flowhunt.models.public_status_subscribe_request import PublicStatusSubscribeRequest
from flowhunt.models.public_status_subscribe_response import PublicStatusSubscribeResponse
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
    api_instance = flowhunt.AmICitedPublicStatusApi(api_client)
    slug = 'slug_example' # str | 
    public_status_subscribe_request = flowhunt.PublicStatusSubscribeRequest() # PublicStatusSubscribeRequest | 

    try:
        # Subscribe Public Status Page
        api_response = api_instance.subscribe_public_status_page(slug, public_status_subscribe_request)
        print("The response of AmICitedPublicStatusApi->subscribe_public_status_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPublicStatusApi->subscribe_public_status_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **str**|  | 
 **public_status_subscribe_request** | [**PublicStatusSubscribeRequest**](PublicStatusSubscribeRequest.md)|  | 

### Return type

[**PublicStatusSubscribeResponse**](PublicStatusSubscribeResponse.md)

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

# **unsubscribe_status_page_confirm**
> str unsubscribe_status_page_confirm(unsubscribe_token)

Unsubscribe Status Page Confirm

Render a one-click confirm form for the email footer link.

GET must not mutate: email-client and security link prefetchers (Outlook
Safe Links, antivirus scanners) fetch footer links on delivery, so a
destructive GET would silently unsubscribe confirmed users. The actual
delete happens on the POST below, which prefetchers never issue.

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
    api_instance = flowhunt.AmICitedPublicStatusApi(api_client)
    unsubscribe_token = 'unsubscribe_token_example' # str | 

    try:
        # Unsubscribe Status Page Confirm
        api_response = api_instance.unsubscribe_status_page_confirm(unsubscribe_token)
        print("The response of AmICitedPublicStatusApi->unsubscribe_status_page_confirm:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPublicStatusApi->unsubscribe_status_page_confirm: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **unsubscribe_token** | **str**|  | 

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

# **unsubscribe_status_page_subscription**
> str unsubscribe_status_page_subscription(unsubscribe_token)

Unsubscribe Status Page Subscription

Delete the subscription (invoked by the confirm form's POST).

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
    api_instance = flowhunt.AmICitedPublicStatusApi(api_client)
    unsubscribe_token = 'unsubscribe_token_example' # str | 

    try:
        # Unsubscribe Status Page Subscription
        api_response = api_instance.unsubscribe_status_page_subscription(unsubscribe_token)
        print("The response of AmICitedPublicStatusApi->unsubscribe_status_page_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPublicStatusApi->unsubscribe_status_page_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **unsubscribe_token** | **str**|  | 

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

