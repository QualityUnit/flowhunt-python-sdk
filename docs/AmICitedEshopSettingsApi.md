# flowhunt.AmICitedEshopSettingsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**clear_marketing_channel_days**](AmICitedEshopSettingsApi.md#clear_marketing_channel_days) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | Clear Marketing Channel Days
[**delete_eshop_cost_inputs**](AmICitedEshopSettingsApi.md#delete_eshop_cost_inputs) | **DELETE** /v2/amicited/eshop-settings/cost-inputs/{effective_from} | Delete Eshop Cost Inputs
[**delete_eshop_custom_cost**](AmICitedEshopSettingsApi.md#delete_eshop_custom_cost) | **DELETE** /v2/amicited/eshop-settings/custom-costs/{cost_id} | Delete Eshop Custom Cost
[**delete_eshop_product_cost**](AmICitedEshopSettingsApi.md#delete_eshop_product_cost) | **DELETE** /v2/amicited/eshop-settings/product-costs/{effective_from} | Delete Eshop Product Cost
[**delete_eshop_profit_plan**](AmICitedEshopSettingsApi.md#delete_eshop_profit_plan) | **DELETE** /v2/amicited/eshop-settings/profit-plans/{period_start} | Delete Eshop Profit Plan
[**delete_marketing_channel**](AmICitedEshopSettingsApi.md#delete_marketing_channel) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id} | Delete Marketing Channel
[**export_eshop_custom_costs**](AmICitedEshopSettingsApi.md#export_eshop_custom_costs) | **GET** /v2/amicited/eshop-settings/custom-costs/export | Export Eshop Custom Costs
[**export_eshop_product_costs**](AmICitedEshopSettingsApi.md#export_eshop_product_costs) | **GET** /v2/amicited/eshop-settings/product-costs/export | Export Eshop Product Costs
[**export_marketing_channel_days**](AmICitedEshopSettingsApi.md#export_marketing_channel_days) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/export | Export Marketing Channel Days
[**get_current_eshop_profit_plan**](AmICitedEshopSettingsApi.md#get_current_eshop_profit_plan) | **GET** /v2/amicited/eshop-settings/profit-plans/current | Get Current Eshop Profit Plan
[**get_eshop_settings**](AmICitedEshopSettingsApi.md#get_eshop_settings) | **GET** /v2/amicited/eshop-settings | Get Eshop Settings
[**import_eshop_custom_costs**](AmICitedEshopSettingsApi.md#import_eshop_custom_costs) | **POST** /v2/amicited/eshop-settings/custom-costs/import | Import Eshop Custom Costs
[**import_eshop_product_costs**](AmICitedEshopSettingsApi.md#import_eshop_product_costs) | **POST** /v2/amicited/eshop-settings/product-costs/import | Import Eshop Product Costs
[**import_marketing_channel_days**](AmICitedEshopSettingsApi.md#import_marketing_channel_days) | **POST** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/import | Import Marketing Channel Days
[**import_marketing_channels**](AmICitedEshopSettingsApi.md#import_marketing_channels) | **POST** /v2/amicited/eshop-settings/marketing-channels/import | Import Marketing Channels
[**list_eshop_cost_inputs**](AmICitedEshopSettingsApi.md#list_eshop_cost_inputs) | **GET** /v2/amicited/eshop-settings/cost-inputs | List Eshop Cost Inputs
[**list_eshop_costs_in_force**](AmICitedEshopSettingsApi.md#list_eshop_costs_in_force) | **GET** /v2/amicited/eshop-settings/product-costs/current | List Eshop Costs In Force
[**list_eshop_costs_overlapping**](AmICitedEshopSettingsApi.md#list_eshop_costs_overlapping) | **GET** /v2/amicited/eshop-settings/product-costs/history | List Eshop Costs Overlapping
[**list_eshop_currencies**](AmICitedEshopSettingsApi.md#list_eshop_currencies) | **GET** /v2/amicited/eshop-settings/currencies | List Eshop Currencies
[**list_eshop_custom_costs**](AmICitedEshopSettingsApi.md#list_eshop_custom_costs) | **GET** /v2/amicited/eshop-settings/custom-costs | List Eshop Custom Costs
[**list_eshop_payment_map**](AmICitedEshopSettingsApi.md#list_eshop_payment_map) | **GET** /v2/amicited/eshop-settings/payment-map | List Eshop Payment Map
[**list_eshop_product_costs**](AmICitedEshopSettingsApi.md#list_eshop_product_costs) | **GET** /v2/amicited/eshop-settings/product-costs | List Eshop Product Costs
[**list_eshop_profit_plans**](AmICitedEshopSettingsApi.md#list_eshop_profit_plans) | **GET** /v2/amicited/eshop-settings/profit-plans | List Eshop Profit Plans
[**list_eshop_status_map**](AmICitedEshopSettingsApi.md#list_eshop_status_map) | **GET** /v2/amicited/eshop-settings/status-map | List Eshop Status Map
[**list_marketing_channel_days**](AmICitedEshopSettingsApi.md#list_marketing_channel_days) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | List Marketing Channel Days
[**list_marketing_channels**](AmICitedEshopSettingsApi.md#list_marketing_channels) | **GET** /v2/amicited/eshop-settings/marketing-channels | List Marketing Channels
[**set_eshop_customer_identity**](AmICitedEshopSettingsApi.md#set_eshop_customer_identity) | **PUT** /v2/amicited/eshop-settings/customer-identity | Set Eshop Customer Identity
[**set_eshop_product_cost**](AmICitedEshopSettingsApi.md#set_eshop_product_cost) | **PUT** /v2/amicited/eshop-settings/product-costs/current | Set Eshop Product Cost
[**set_eshop_product_costs**](AmICitedEshopSettingsApi.md#set_eshop_product_costs) | **PUT** /v2/amicited/eshop-settings/product-costs/current/batch | Set Eshop Product Costs
[**update_eshop_settings**](AmICitedEshopSettingsApi.md#update_eshop_settings) | **PUT** /v2/amicited/eshop-settings | Update Eshop Settings
[**upsert_eshop_cost_inputs**](AmICitedEshopSettingsApi.md#upsert_eshop_cost_inputs) | **PUT** /v2/amicited/eshop-settings/cost-inputs | Upsert Eshop Cost Inputs
[**upsert_eshop_custom_cost**](AmICitedEshopSettingsApi.md#upsert_eshop_custom_cost) | **PUT** /v2/amicited/eshop-settings/custom-costs | Upsert Eshop Custom Cost
[**upsert_eshop_payment_map**](AmICitedEshopSettingsApi.md#upsert_eshop_payment_map) | **PUT** /v2/amicited/eshop-settings/payment-map | Upsert Eshop Payment Map
[**upsert_eshop_product_cost**](AmICitedEshopSettingsApi.md#upsert_eshop_product_cost) | **PUT** /v2/amicited/eshop-settings/product-costs | Upsert Eshop Product Cost
[**upsert_eshop_profit_plan**](AmICitedEshopSettingsApi.md#upsert_eshop_profit_plan) | **PUT** /v2/amicited/eshop-settings/profit-plans | Upsert Eshop Profit Plan
[**upsert_eshop_status_map**](AmICitedEshopSettingsApi.md#upsert_eshop_status_map) | **PUT** /v2/amicited/eshop-settings/status-map | Upsert Eshop Status Map
[**upsert_marketing_channel**](AmICitedEshopSettingsApi.md#upsert_marketing_channel) | **PUT** /v2/amicited/eshop-settings/marketing-channels | Upsert Marketing Channel


# **clear_marketing_channel_days**
> clear_marketing_channel_days(channel_id, workspace_id, domain_id)

Clear Marketing Channel Days

Remove every imported daily row of one channel.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    channel_id = 'channel_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Clear Marketing Channel Days
        api_instance.clear_marketing_channel_days(channel_id, workspace_id, domain_id)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->clear_marketing_channel_days: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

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

# **delete_eshop_cost_inputs**
> delete_eshop_cost_inputs(effective_from, workspace_id, domain_id)

Delete Eshop Cost Inputs

Delete one cost-input period.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    effective_from = '2013-10-20' # date | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Delete Eshop Cost Inputs
        api_instance.delete_eshop_cost_inputs(effective_from, workspace_id, domain_id)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->delete_eshop_cost_inputs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **effective_from** | **date**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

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

# **delete_eshop_custom_cost**
> delete_eshop_custom_cost(cost_id, workspace_id, domain_id)

Delete Eshop Custom Cost

Delete one custom cost.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    cost_id = 'cost_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Delete Eshop Custom Cost
        api_instance.delete_eshop_custom_cost(cost_id, workspace_id, domain_id)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->delete_eshop_custom_cost: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cost_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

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

# **delete_eshop_product_cost**
> delete_eshop_product_cost(effective_from, workspace_id, domain_id, product_key)

Delete Eshop Product Cost

Delete one product's cost period.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    effective_from = '2013-10-20' # date | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    product_key = 'product_key_example' # str | 

    try:
        # Delete Eshop Product Cost
        api_instance.delete_eshop_product_cost(effective_from, workspace_id, domain_id, product_key)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->delete_eshop_product_cost: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **effective_from** | **date**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **product_key** | **str**|  | 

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

# **delete_eshop_profit_plan**
> delete_eshop_profit_plan(period_start, workspace_id, domain_id)

Delete Eshop Profit Plan

Delete one profit-plan period.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    period_start = '2013-10-20' # date | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Delete Eshop Profit Plan
        api_instance.delete_eshop_profit_plan(period_start, workspace_id, domain_id)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->delete_eshop_profit_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **period_start** | **date**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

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

# **delete_marketing_channel**
> delete_marketing_channel(channel_id, workspace_id, domain_id)

Delete Marketing Channel

Delete a channel and its daily rows; its costs stay, unassigned.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    channel_id = 'channel_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Delete Marketing Channel
        api_instance.delete_marketing_channel(channel_id, workspace_id, domain_id)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->delete_marketing_channel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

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

# **export_eshop_custom_costs**
> object export_eshop_custom_costs(workspace_id, domain_id)

Export Eshop Custom Costs

Download the domain's whole custom cost table as CSV.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Export Eshop Custom Costs
        api_response = api_instance.export_eshop_custom_costs(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->export_eshop_custom_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->export_eshop_custom_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

**object**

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

# **export_eshop_product_costs**
> object export_eshop_product_costs(workspace_id, domain_id)

Export Eshop Product Costs

Download the domain's complete cost table as CSV.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Export Eshop Product Costs
        api_response = api_instance.export_eshop_product_costs(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->export_eshop_product_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->export_eshop_product_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

**object**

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

# **export_marketing_channel_days**
> object export_marketing_channel_days(channel_id, workspace_id, domain_id)

Export Marketing Channel Days

Download a channel's daily rows as the CSV the import accepts.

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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    channel_id = 'channel_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Export Marketing Channel Days
        api_response = api_instance.export_marketing_channel_days(channel_id, workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->export_marketing_channel_days:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->export_marketing_channel_days: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

**object**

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

# **get_current_eshop_profit_plan**
> AmICitedEshopProfitPlanResponse get_current_eshop_profit_plan(workspace_id, domain_id)

Get Current Eshop Profit Plan

Return the profit plan covering today, or null when none does.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_profit_plan_response import AmICitedEshopProfitPlanResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Current Eshop Profit Plan
        api_response = api_instance.get_current_eshop_profit_plan(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->get_current_eshop_profit_plan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->get_current_eshop_profit_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AmICitedEshopProfitPlanResponse**](AmICitedEshopProfitPlanResponse.md)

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

# **get_eshop_settings**
> AmICitedEshopSettingsResponse get_eshop_settings(workspace_id, domain_id)

Get Eshop Settings

Return a domain's reporting currency and exchange rates.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_settings_response import AmICitedEshopSettingsResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Eshop Settings
        api_response = api_instance.get_eshop_settings(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->get_eshop_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->get_eshop_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AmICitedEshopSettingsResponse**](AmICitedEshopSettingsResponse.md)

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

# **import_eshop_custom_costs**
> AmICitedEshopProductCostImportResponse import_eshop_custom_costs(workspace_id, domain_id, file)

Import Eshop Custom Costs

Replace the domain's custom costs with an uploaded file.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_import_response import AmICitedEshopProductCostImportResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    file = None # bytearray | CSV matching the export's header

    try:
        # Import Eshop Custom Costs
        api_response = api_instance.import_eshop_custom_costs(workspace_id, domain_id, file)
        print("The response of AmICitedEshopSettingsApi->import_eshop_custom_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->import_eshop_custom_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **file** | **bytearray**| CSV matching the export&#39;s header | 

### Return type

[**AmICitedEshopProductCostImportResponse**](AmICitedEshopProductCostImportResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_eshop_product_costs**
> AmICitedEshopProductCostImportResponse import_eshop_product_costs(workspace_id, domain_id, file)

Import Eshop Product Costs

Replace the domain's cost table with an uploaded file.

The whole file is read before anything is written, because the import is
all-or-nothing: a partially applied cost table computes margins from a
mixture of two versions with nothing recording which line came from which.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_import_response import AmICitedEshopProductCostImportResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    file = None # bytearray | CSV matching the export's header

    try:
        # Import Eshop Product Costs
        api_response = api_instance.import_eshop_product_costs(workspace_id, domain_id, file)
        print("The response of AmICitedEshopSettingsApi->import_eshop_product_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->import_eshop_product_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **file** | **bytearray**| CSV matching the export&#39;s header | 

### Return type

[**AmICitedEshopProductCostImportResponse**](AmICitedEshopProductCostImportResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_marketing_channel_days**
> AmICitedMarketingChannelDayImportResponse import_marketing_channel_days(channel_id, workspace_id, domain_id, file)

Import Marketing Channel Days

Replace a channel's daily rows over the dates the file covers.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_marketing_channel_day_import_response import AmICitedMarketingChannelDayImportResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    channel_id = 'channel_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    file = None # bytearray | CSV: date, spend, and optionally sub_label, clicks, ...

    try:
        # Import Marketing Channel Days
        api_response = api_instance.import_marketing_channel_days(channel_id, workspace_id, domain_id, file)
        print("The response of AmICitedEshopSettingsApi->import_marketing_channel_days:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->import_marketing_channel_days: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **file** | **bytearray**| CSV: date, spend, and optionally sub_label, clicks, ... | 

### Return type

[**AmICitedMarketingChannelDayImportResponse**](AmICitedMarketingChannelDayImportResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_marketing_channels**
> AmICitedEshopProductCostImportResponse import_marketing_channels(workspace_id, domain_id, file)

Import Marketing Channels

Create or update channels from a list file, matched by name.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_import_response import AmICitedEshopProductCostImportResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    file = None # bytearray | CSV: name, kind, optional ad_platform

    try:
        # Import Marketing Channels
        api_response = api_instance.import_marketing_channels(workspace_id, domain_id, file)
        print("The response of AmICitedEshopSettingsApi->import_marketing_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->import_marketing_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **file** | **bytearray**| CSV: name, kind, optional ad_platform | 

### Return type

[**AmICitedEshopProductCostImportResponse**](AmICitedEshopProductCostImportResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_eshop_cost_inputs**
> List[AmICitedEshopCostInputsResponse] list_eshop_cost_inputs(workspace_id, domain_id)

List Eshop Cost Inputs

List every cost-input period for a domain, oldest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_cost_inputs_response import AmICitedEshopCostInputsResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Eshop Cost Inputs
        api_response = api_instance.list_eshop_cost_inputs(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_eshop_cost_inputs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_cost_inputs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedEshopCostInputsResponse]**](AmICitedEshopCostInputsResponse.md)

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

# **list_eshop_costs_in_force**
> List[AmICitedEshopProductCostInForceResponse] list_eshop_costs_in_force(workspace_id, domain_id)

List Eshop Costs In Force

List each product's cost as it stands today, one row per product.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_in_force_response import AmICitedEshopProductCostInForceResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Eshop Costs In Force
        api_response = api_instance.list_eshop_costs_in_force(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_eshop_costs_in_force:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_costs_in_force: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedEshopProductCostInForceResponse]**](AmICitedEshopProductCostInForceResponse.md)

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

# **list_eshop_costs_overlapping**
> List[AmICitedEshopProductCostResponse] list_eshop_costs_overlapping(workspace_id, domain_id, start, end)

List Eshop Costs Overlapping

List every cost period touching a window, for the per-product charts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_response import AmICitedEshopProductCostResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    start = '2013-10-20' # date | First day of the window
    end = '2013-10-20' # date | Last day of the window

    try:
        # List Eshop Costs Overlapping
        api_response = api_instance.list_eshop_costs_overlapping(workspace_id, domain_id, start, end)
        print("The response of AmICitedEshopSettingsApi->list_eshop_costs_overlapping:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_costs_overlapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **start** | **date**| First day of the window | 
 **end** | **date**| Last day of the window | 

### Return type

[**List[AmICitedEshopProductCostResponse]**](AmICitedEshopProductCostResponse.md)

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

# **list_eshop_currencies**
> List[AmICitedEshopCurrencyResponse] list_eshop_currencies(workspace_id, domain_id, start=start, end=end, comparison_end=comparison_end)

List Eshop Currencies

List every published currency with its history over a window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_currency_response import AmICitedEshopCurrencyResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    start = '2013-10-20' # date | First day of the window (optional)
    end = '2013-10-20' # date | Last day of the window (optional)
    comparison_end = '2013-10-20' # date | Last day of the period rates are compared against (optional)

    try:
        # List Eshop Currencies
        api_response = api_instance.list_eshop_currencies(workspace_id, domain_id, start=start, end=end, comparison_end=comparison_end)
        print("The response of AmICitedEshopSettingsApi->list_eshop_currencies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_currencies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **start** | **date**| First day of the window | [optional] 
 **end** | **date**| Last day of the window | [optional] 
 **comparison_end** | **date**| Last day of the period rates are compared against | [optional] 

### Return type

[**List[AmICitedEshopCurrencyResponse]**](AmICitedEshopCurrencyResponse.md)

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

# **list_eshop_custom_costs**
> List[AmICitedEshopCustomCostResponse] list_eshop_custom_costs(workspace_id, domain_id)

List Eshop Custom Costs

List every cost no order line explains.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_custom_cost_response import AmICitedEshopCustomCostResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Eshop Custom Costs
        api_response = api_instance.list_eshop_custom_costs(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_eshop_custom_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_custom_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedEshopCustomCostResponse]**](AmICitedEshopCustomCostResponse.md)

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

# **list_eshop_payment_map**
> List[AmICitedEshopPaymentMapResponse] list_eshop_payment_map(workspace_id, domain_id)

List Eshop Payment Map

List every mapped payment method for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_payment_map_response import AmICitedEshopPaymentMapResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Eshop Payment Map
        api_response = api_instance.list_eshop_payment_map(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_eshop_payment_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_payment_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedEshopPaymentMapResponse]**](AmICitedEshopPaymentMapResponse.md)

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

# **list_eshop_product_costs**
> AmICitedEshopProductCostsPageResponse list_eshop_product_costs(workspace_id, domain_id, offset=offset, limit=limit)

List Eshop Product Costs

List one page of purchase costs with the total row count.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_costs_page_response import AmICitedEshopProductCostsPageResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List Eshop Product Costs
        api_response = api_instance.list_eshop_product_costs(workspace_id, domain_id, offset=offset, limit=limit)
        print("The response of AmICitedEshopSettingsApi->list_eshop_product_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_product_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**AmICitedEshopProductCostsPageResponse**](AmICitedEshopProductCostsPageResponse.md)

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

# **list_eshop_profit_plans**
> List[AmICitedEshopProfitPlanResponse] list_eshop_profit_plans(workspace_id, domain_id)

List Eshop Profit Plans

List every profit-plan period for a domain, oldest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_profit_plan_response import AmICitedEshopProfitPlanResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Eshop Profit Plans
        api_response = api_instance.list_eshop_profit_plans(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_eshop_profit_plans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_profit_plans: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedEshopProfitPlanResponse]**](AmICitedEshopProfitPlanResponse.md)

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

# **list_eshop_status_map**
> List[AmICitedEshopStatusMapResponse] list_eshop_status_map(workspace_id, domain_id)

List Eshop Status Map

List every mapped order status for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_status_map_response import AmICitedEshopStatusMapResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Eshop Status Map
        api_response = api_instance.list_eshop_status_map(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_eshop_status_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_eshop_status_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedEshopStatusMapResponse]**](AmICitedEshopStatusMapResponse.md)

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

# **list_marketing_channel_days**
> List[AmICitedMarketingChannelDayResponse] list_marketing_channel_days(channel_id, workspace_id, domain_id)

List Marketing Channel Days

List every imported daily row of one channel, oldest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_marketing_channel_day_response import AmICitedMarketingChannelDayResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    channel_id = 'channel_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Marketing Channel Days
        api_response = api_instance.list_marketing_channel_days(channel_id, workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_marketing_channel_days:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_marketing_channel_days: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedMarketingChannelDayResponse]**](AmICitedMarketingChannelDayResponse.md)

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

# **list_marketing_channels**
> List[AmICitedMarketingChannelResponse] list_marketing_channels(workspace_id, domain_id)

List Marketing Channels

List the domain's custom marketing channels.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_marketing_channel_response import AmICitedMarketingChannelResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Marketing Channels
        api_response = api_instance.list_marketing_channels(workspace_id, domain_id)
        print("The response of AmICitedEshopSettingsApi->list_marketing_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->list_marketing_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**List[AmICitedMarketingChannelResponse]**](AmICitedMarketingChannelResponse.md)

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

# **set_eshop_customer_identity**
> AmICitedEshopSettingsResponse set_eshop_customer_identity(workspace_id, domain_id, am_i_cited_eshop_customer_identity_request)

Set Eshop Customer Identity

Record whether this shop's customers may be stored as themselves.

Separate from the settings PUT because it is answered while the shop is
being connected, before a reporting currency exists to send with it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_customer_identity_request import AmICitedEshopCustomerIdentityRequest
from flowhunt.models.am_i_cited_eshop_settings_response import AmICitedEshopSettingsResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_customer_identity_request = flowhunt.AmICitedEshopCustomerIdentityRequest() # AmICitedEshopCustomerIdentityRequest | 

    try:
        # Set Eshop Customer Identity
        api_response = api_instance.set_eshop_customer_identity(workspace_id, domain_id, am_i_cited_eshop_customer_identity_request)
        print("The response of AmICitedEshopSettingsApi->set_eshop_customer_identity:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->set_eshop_customer_identity: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_customer_identity_request** | [**AmICitedEshopCustomerIdentityRequest**](AmICitedEshopCustomerIdentityRequest.md)|  | 

### Return type

[**AmICitedEshopSettingsResponse**](AmICitedEshopSettingsResponse.md)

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

# **set_eshop_product_cost**
> AmICitedEshopProductCostResponse set_eshop_product_cost(workspace_id, domain_id, am_i_cited_eshop_product_cost_set_request)

Set Eshop Product Cost

Record what a product costs from today, keeping what it cost before.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_response import AmICitedEshopProductCostResponse
from flowhunt.models.am_i_cited_eshop_product_cost_set_request import AmICitedEshopProductCostSetRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_product_cost_set_request = flowhunt.AmICitedEshopProductCostSetRequest() # AmICitedEshopProductCostSetRequest | 

    try:
        # Set Eshop Product Cost
        api_response = api_instance.set_eshop_product_cost(workspace_id, domain_id, am_i_cited_eshop_product_cost_set_request)
        print("The response of AmICitedEshopSettingsApi->set_eshop_product_cost:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->set_eshop_product_cost: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_product_cost_set_request** | [**AmICitedEshopProductCostSetRequest**](AmICitedEshopProductCostSetRequest.md)|  | 

### Return type

[**AmICitedEshopProductCostResponse**](AmICitedEshopProductCostResponse.md)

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

# **set_eshop_product_costs**
> AmICitedEshopProductCostBatchResponse set_eshop_product_costs(workspace_id, domain_id, am_i_cited_eshop_product_cost_batch_request)

Set Eshop Product Costs

Record several products' costs from today, keeping their history.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_batch_request import AmICitedEshopProductCostBatchRequest
from flowhunt.models.am_i_cited_eshop_product_cost_batch_response import AmICitedEshopProductCostBatchResponse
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_product_cost_batch_request = flowhunt.AmICitedEshopProductCostBatchRequest() # AmICitedEshopProductCostBatchRequest | 

    try:
        # Set Eshop Product Costs
        api_response = api_instance.set_eshop_product_costs(workspace_id, domain_id, am_i_cited_eshop_product_cost_batch_request)
        print("The response of AmICitedEshopSettingsApi->set_eshop_product_costs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->set_eshop_product_costs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_product_cost_batch_request** | [**AmICitedEshopProductCostBatchRequest**](AmICitedEshopProductCostBatchRequest.md)|  | 

### Return type

[**AmICitedEshopProductCostBatchResponse**](AmICitedEshopProductCostBatchResponse.md)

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

# **update_eshop_settings**
> AmICitedEshopSettingsResponse update_eshop_settings(workspace_id, domain_id, am_i_cited_eshop_settings_update_request)

Update Eshop Settings

Set a domain's reporting currency and exchange rates.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_settings_response import AmICitedEshopSettingsResponse
from flowhunt.models.am_i_cited_eshop_settings_update_request import AmICitedEshopSettingsUpdateRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_settings_update_request = flowhunt.AmICitedEshopSettingsUpdateRequest() # AmICitedEshopSettingsUpdateRequest | 

    try:
        # Update Eshop Settings
        api_response = api_instance.update_eshop_settings(workspace_id, domain_id, am_i_cited_eshop_settings_update_request)
        print("The response of AmICitedEshopSettingsApi->update_eshop_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->update_eshop_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_settings_update_request** | [**AmICitedEshopSettingsUpdateRequest**](AmICitedEshopSettingsUpdateRequest.md)|  | 

### Return type

[**AmICitedEshopSettingsResponse**](AmICitedEshopSettingsResponse.md)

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

# **upsert_eshop_cost_inputs**
> AmICitedEshopCostInputsResponse upsert_eshop_cost_inputs(workspace_id, domain_id, am_i_cited_eshop_cost_inputs_upsert_request)

Upsert Eshop Cost Inputs

Create or replace one cost-input period.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_cost_inputs_response import AmICitedEshopCostInputsResponse
from flowhunt.models.am_i_cited_eshop_cost_inputs_upsert_request import AmICitedEshopCostInputsUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_cost_inputs_upsert_request = flowhunt.AmICitedEshopCostInputsUpsertRequest() # AmICitedEshopCostInputsUpsertRequest | 

    try:
        # Upsert Eshop Cost Inputs
        api_response = api_instance.upsert_eshop_cost_inputs(workspace_id, domain_id, am_i_cited_eshop_cost_inputs_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_eshop_cost_inputs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_eshop_cost_inputs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_cost_inputs_upsert_request** | [**AmICitedEshopCostInputsUpsertRequest**](AmICitedEshopCostInputsUpsertRequest.md)|  | 

### Return type

[**AmICitedEshopCostInputsResponse**](AmICitedEshopCostInputsResponse.md)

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

# **upsert_eshop_custom_cost**
> AmICitedEshopCustomCostResponse upsert_eshop_custom_cost(workspace_id, domain_id, am_i_cited_eshop_custom_cost_upsert_request)

Upsert Eshop Custom Cost

Create or edit one custom cost.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_custom_cost_response import AmICitedEshopCustomCostResponse
from flowhunt.models.am_i_cited_eshop_custom_cost_upsert_request import AmICitedEshopCustomCostUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_custom_cost_upsert_request = flowhunt.AmICitedEshopCustomCostUpsertRequest() # AmICitedEshopCustomCostUpsertRequest | 

    try:
        # Upsert Eshop Custom Cost
        api_response = api_instance.upsert_eshop_custom_cost(workspace_id, domain_id, am_i_cited_eshop_custom_cost_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_eshop_custom_cost:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_eshop_custom_cost: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_custom_cost_upsert_request** | [**AmICitedEshopCustomCostUpsertRequest**](AmICitedEshopCustomCostUpsertRequest.md)|  | 

### Return type

[**AmICitedEshopCustomCostResponse**](AmICitedEshopCustomCostResponse.md)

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

# **upsert_eshop_payment_map**
> List[AmICitedEshopPaymentMapResponse] upsert_eshop_payment_map(workspace_id, domain_id, am_i_cited_eshop_payment_map_upsert_request)

Upsert Eshop Payment Map

Create or replace mapped payment methods for one platform.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_payment_map_response import AmICitedEshopPaymentMapResponse
from flowhunt.models.am_i_cited_eshop_payment_map_upsert_request import AmICitedEshopPaymentMapUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_payment_map_upsert_request = flowhunt.AmICitedEshopPaymentMapUpsertRequest() # AmICitedEshopPaymentMapUpsertRequest | 

    try:
        # Upsert Eshop Payment Map
        api_response = api_instance.upsert_eshop_payment_map(workspace_id, domain_id, am_i_cited_eshop_payment_map_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_eshop_payment_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_eshop_payment_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_payment_map_upsert_request** | [**AmICitedEshopPaymentMapUpsertRequest**](AmICitedEshopPaymentMapUpsertRequest.md)|  | 

### Return type

[**List[AmICitedEshopPaymentMapResponse]**](AmICitedEshopPaymentMapResponse.md)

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

# **upsert_eshop_product_cost**
> AmICitedEshopProductCostResponse upsert_eshop_product_cost(workspace_id, domain_id, am_i_cited_eshop_product_cost_upsert_request)

Upsert Eshop Product Cost

Create or replace one product's cost for one period.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_product_cost_response import AmICitedEshopProductCostResponse
from flowhunt.models.am_i_cited_eshop_product_cost_upsert_request import AmICitedEshopProductCostUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_product_cost_upsert_request = flowhunt.AmICitedEshopProductCostUpsertRequest() # AmICitedEshopProductCostUpsertRequest | 

    try:
        # Upsert Eshop Product Cost
        api_response = api_instance.upsert_eshop_product_cost(workspace_id, domain_id, am_i_cited_eshop_product_cost_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_eshop_product_cost:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_eshop_product_cost: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_product_cost_upsert_request** | [**AmICitedEshopProductCostUpsertRequest**](AmICitedEshopProductCostUpsertRequest.md)|  | 

### Return type

[**AmICitedEshopProductCostResponse**](AmICitedEshopProductCostResponse.md)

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

# **upsert_eshop_profit_plan**
> AmICitedEshopProfitPlanResponse upsert_eshop_profit_plan(workspace_id, domain_id, am_i_cited_eshop_profit_plan_upsert_request)

Upsert Eshop Profit Plan

Create or replace one profit-plan period.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_profit_plan_response import AmICitedEshopProfitPlanResponse
from flowhunt.models.am_i_cited_eshop_profit_plan_upsert_request import AmICitedEshopProfitPlanUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_profit_plan_upsert_request = flowhunt.AmICitedEshopProfitPlanUpsertRequest() # AmICitedEshopProfitPlanUpsertRequest | 

    try:
        # Upsert Eshop Profit Plan
        api_response = api_instance.upsert_eshop_profit_plan(workspace_id, domain_id, am_i_cited_eshop_profit_plan_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_eshop_profit_plan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_eshop_profit_plan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_profit_plan_upsert_request** | [**AmICitedEshopProfitPlanUpsertRequest**](AmICitedEshopProfitPlanUpsertRequest.md)|  | 

### Return type

[**AmICitedEshopProfitPlanResponse**](AmICitedEshopProfitPlanResponse.md)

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

# **upsert_eshop_status_map**
> List[AmICitedEshopStatusMapResponse] upsert_eshop_status_map(workspace_id, domain_id, am_i_cited_eshop_status_map_upsert_request)

Upsert Eshop Status Map

Create or replace mapped order statuses for one platform.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_eshop_status_map_response import AmICitedEshopStatusMapResponse
from flowhunt.models.am_i_cited_eshop_status_map_upsert_request import AmICitedEshopStatusMapUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_eshop_status_map_upsert_request = flowhunt.AmICitedEshopStatusMapUpsertRequest() # AmICitedEshopStatusMapUpsertRequest | 

    try:
        # Upsert Eshop Status Map
        api_response = api_instance.upsert_eshop_status_map(workspace_id, domain_id, am_i_cited_eshop_status_map_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_eshop_status_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_eshop_status_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_eshop_status_map_upsert_request** | [**AmICitedEshopStatusMapUpsertRequest**](AmICitedEshopStatusMapUpsertRequest.md)|  | 

### Return type

[**List[AmICitedEshopStatusMapResponse]**](AmICitedEshopStatusMapResponse.md)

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

# **upsert_marketing_channel**
> AmICitedMarketingChannelResponse upsert_marketing_channel(workspace_id, domain_id, am_i_cited_marketing_channel_upsert_request)

Upsert Marketing Channel

Create or edit one marketing channel.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_marketing_channel_response import AmICitedMarketingChannelResponse
from flowhunt.models.am_i_cited_marketing_channel_upsert_request import AmICitedMarketingChannelUpsertRequest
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
    api_instance = flowhunt.AmICitedEshopSettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    am_i_cited_marketing_channel_upsert_request = flowhunt.AmICitedMarketingChannelUpsertRequest() # AmICitedMarketingChannelUpsertRequest | 

    try:
        # Upsert Marketing Channel
        api_response = api_instance.upsert_marketing_channel(workspace_id, domain_id, am_i_cited_marketing_channel_upsert_request)
        print("The response of AmICitedEshopSettingsApi->upsert_marketing_channel:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedEshopSettingsApi->upsert_marketing_channel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **am_i_cited_marketing_channel_upsert_request** | [**AmICitedMarketingChannelUpsertRequest**](AmICitedMarketingChannelUpsertRequest.md)|  | 

### Return type

[**AmICitedMarketingChannelResponse**](AmICitedMarketingChannelResponse.md)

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

