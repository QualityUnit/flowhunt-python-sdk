# flowhunt.ProductFruitsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_product_fruits_kb_categories**](ProductFruitsApi.md#list_product_fruits_kb_categories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories
[**list_product_fruits_kb_languages**](ProductFruitsApi.md#list_product_fruits_kb_languages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages


# **list_product_fruits_kb_categories**
> List[ProductFruitsKBCategoryResponse] list_product_fruits_kb_categories(workspace_id)

List Product Fruits Kb Categories

List the workspace's Product Fruits knowledge base categories.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.product_fruits_kb_category_response import ProductFruitsKBCategoryResponse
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
    api_instance = flowhunt.ProductFruitsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Product Fruits Kb Categories
        api_response = api_instance.list_product_fruits_kb_categories(workspace_id)
        print("The response of ProductFruitsApi->list_product_fruits_kb_categories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProductFruitsApi->list_product_fruits_kb_categories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[ProductFruitsKBCategoryResponse]**](ProductFruitsKBCategoryResponse.md)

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

# **list_product_fruits_kb_languages**
> ProductFruitsKBLanguagesResponse list_product_fruits_kb_languages(workspace_id)

List Product Fruits Kb Languages

List the language codes the workspace's knowledge base publishes in.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.product_fruits_kb_languages_response import ProductFruitsKBLanguagesResponse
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
    api_instance = flowhunt.ProductFruitsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Product Fruits Kb Languages
        api_response = api_instance.list_product_fruits_kb_languages(workspace_id)
        print("The response of ProductFruitsApi->list_product_fruits_kb_languages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProductFruitsApi->list_product_fruits_kb_languages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**ProductFruitsKBLanguagesResponse**](ProductFruitsKBLanguagesResponse.md)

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

