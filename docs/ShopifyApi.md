# flowhunt.ShopifyApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**content_updated**](ShopifyApi.md#content_updated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated
[**customer_data_request**](ShopifyApi.md#customer_data_request) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
[**customer_redact**](ShopifyApi.md#customer_redact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
[**get_shopify**](ShopifyApi.md#get_shopify) | **GET** /v2/integrations/shopify/ | Get Shopify
[**shop_redact**](ShopifyApi.md#shop_redact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact


# **content_updated**
> object content_updated(content_update_payload, x_shopify_topic=x_shopify_topic, x_shopify_shop_domain=x_shopify_shop_domain, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Content Updated

Queue a re-apply for a product, collection, page or article that changed.

An unknown topic is acknowledged and dropped rather than refused, so a
subscription added on the Shopify side ahead of a deploy does not pile up
retries.

### Example


```python
import flowhunt
from flowhunt.models.content_update_payload import ContentUpdatePayload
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
    api_instance = flowhunt.ShopifyApi(api_client)
    content_update_payload = flowhunt.ContentUpdatePayload() # ContentUpdatePayload | 
    x_shopify_topic = '' # str |  (optional) (default to '')
    x_shopify_shop_domain = '' # str |  (optional) (default to '')
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Content Updated
        api_response = api_instance.content_updated(content_update_payload, x_shopify_topic=x_shopify_topic, x_shopify_shop_domain=x_shopify_shop_domain, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of ShopifyApi->content_updated:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShopifyApi->content_updated: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **content_update_payload** | [**ContentUpdatePayload**](ContentUpdatePayload.md)|  | 
 **x_shopify_topic** | **str**|  | [optional] [default to &#39;&#39;]
 **x_shopify_shop_domain** | **str**|  | [optional] [default to &#39;&#39;]
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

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

# **customer_data_request**
> object customer_data_request(customer_data_request_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Customer Data Request

Handle a ``customers/data_request`` webhook from Shopify.

Called when a shopper asks the store owner for the data an app holds on them.

### Example


```python
import flowhunt
from flowhunt.models.customer_data_request_payload import CustomerDataRequestPayload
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
    api_instance = flowhunt.ShopifyApi(api_client)
    customer_data_request_payload = flowhunt.CustomerDataRequestPayload() # CustomerDataRequestPayload | 
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Customer Data Request
        api_response = api_instance.customer_data_request(customer_data_request_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of ShopifyApi->customer_data_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShopifyApi->customer_data_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_data_request_payload** | [**CustomerDataRequestPayload**](CustomerDataRequestPayload.md)|  | 
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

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

# **customer_redact**
> object customer_redact(customer_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Customer Redact

Handle a ``customers/redact`` webhook from Shopify.

Called when a shopper asks for their data to be erased.

### Example


```python
import flowhunt
from flowhunt.models.customer_redact_payload import CustomerRedactPayload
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
    api_instance = flowhunt.ShopifyApi(api_client)
    customer_redact_payload = flowhunt.CustomerRedactPayload() # CustomerRedactPayload | 
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Customer Redact
        api_response = api_instance.customer_redact(customer_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of ShopifyApi->customer_redact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShopifyApi->customer_redact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_redact_payload** | [**CustomerRedactPayload**](CustomerRedactPayload.md)|  | 
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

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

# **get_shopify**
> ShopifyIntegrationResponse get_shopify(workspace_id)

Get Shopify

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.shopify_integration_response import ShopifyIntegrationResponse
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
    api_instance = flowhunt.ShopifyApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Shopify
        api_response = api_instance.get_shopify(workspace_id)
        print("The response of ShopifyApi->get_shopify:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShopifyApi->get_shopify: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**ShopifyIntegrationResponse**](ShopifyIntegrationResponse.md)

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

# **shop_redact**
> object shop_redact(shop_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Shop Redact

Handle a ``shop/redact`` webhook from Shopify.

Sent 48 hours after a store owner uninstalls the app.

### Example


```python
import flowhunt
from flowhunt.models.shop_redact_payload import ShopRedactPayload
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
    api_instance = flowhunt.ShopifyApi(api_client)
    shop_redact_payload = flowhunt.ShopRedactPayload() # ShopRedactPayload | 
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Shop Redact
        api_response = api_instance.shop_redact(shop_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of ShopifyApi->shop_redact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShopifyApi->shop_redact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shop_redact_payload** | [**ShopRedactPayload**](ShopRedactPayload.md)|  | 
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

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

