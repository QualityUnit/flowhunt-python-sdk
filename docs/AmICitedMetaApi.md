# flowhunt.AmICitedMetaApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_adset_efficiency**](AmICitedMetaApi.md#get_adset_efficiency) | **GET** /v2/amicited/meta-platform/audience-efficiency | Get Adset Efficiency
[**get_attribution_reality**](AmICitedMetaApi.md#get_attribution_reality) | **GET** /v2/amicited/meta-platform/attribution-reality | Get Attribution Reality
[**get_dayparting**](AmICitedMetaApi.md#get_dayparting) | **GET** /v2/amicited/meta-platform/dayparting | Get Dayparting
[**get_meta_campaigns**](AmICitedMetaApi.md#get_meta_campaigns) | **GET** /v2/amicited/meta-platform/campaigns | Get Meta Campaigns
[**get_meta_performance**](AmICitedMetaApi.md#get_meta_performance) | **GET** /v2/amicited/meta-platform/performance | Get Meta Performance
[**get_meta_scaling**](AmICitedMetaApi.md#get_meta_scaling) | **GET** /v2/amicited/meta-platform/scaling | Get Meta Scaling
[**get_new_customer_cac**](AmICitedMetaApi.md#get_new_customer_cac) | **GET** /v2/amicited/meta-platform/new-customer-cac | Get New Customer Cac
[**get_profit_true_roas**](AmICitedMetaApi.md#get_profit_true_roas) | **GET** /v2/amicited/meta-platform/profit-true-roas | Get Profit True Roas
[**get_saturation**](AmICitedMetaApi.md#get_saturation) | **GET** /v2/amicited/meta-platform/saturation | Get Saturation


# **get_adset_efficiency**
> AdsetEfficiencyResponse get_adset_efficiency(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, adset_id=adset_id)

Get Adset Efficiency

Return ad-set delivery metrics with shop-realized order efficiency.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.adset_efficiency_response import AdsetEfficiencyResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)
    adset_id = 'adset_id_example' # str |  (optional)

    try:
        # Get Adset Efficiency
        api_response = api_instance.get_adset_efficiency(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, adset_id=adset_id)
        print("The response of AmICitedMetaApi->get_adset_efficiency:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_adset_efficiency: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 
 **adset_id** | **str**|  | [optional] 

### Return type

[**AdsetEfficiencyResponse**](AdsetEfficiencyResponse.md)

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

# **get_attribution_reality**
> AttributionRealityResponse get_attribution_reality(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Attribution Reality

Return daily Meta claims alongside realized shop orders and revenue.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.attribution_reality_response import AttributionRealityResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Attribution Reality
        api_response = api_instance.get_attribution_reality(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_attribution_reality:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_attribution_reality: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**AttributionRealityResponse**](AttributionRealityResponse.md)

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

# **get_dayparting**
> DaypartingResponse get_dayparting(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Dayparting

Return hourly Meta spend share beside realized shop order share.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.dayparting_response import DaypartingResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Dayparting
        api_response = api_instance.get_dayparting(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_dayparting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_dayparting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**DaypartingResponse**](DaypartingResponse.md)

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

# **get_meta_campaigns**
> MetaCampaignsResponse get_meta_campaigns(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Meta Campaigns

Return Meta campaigns ranked by selected-window spend.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.meta_campaigns_response import MetaCampaignsResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Meta Campaigns
        api_response = api_instance.get_meta_campaigns(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_meta_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_meta_campaigns: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**MetaCampaignsResponse**](MetaCampaignsResponse.md)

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

# **get_meta_performance**
> MetaPerformanceResponse get_meta_performance(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Meta Performance

Return Meta platform spend and delivery day by day.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.meta_performance_response import MetaPerformanceResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Meta Performance
        api_response = api_instance.get_meta_performance(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_meta_performance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_meta_performance: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**MetaPerformanceResponse**](MetaPerformanceResponse.md)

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

# **get_meta_scaling**
> AmICitedMetaScalingResponse get_meta_scaling(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Meta Scaling

Return spend tiers, marginal cost, scale steps and mature customer value.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_meta_scaling_response import AmICitedMetaScalingResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Meta Scaling
        api_response = api_instance.get_meta_scaling(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_meta_scaling:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_meta_scaling: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**AmICitedMetaScalingResponse**](AmICitedMetaScalingResponse.md)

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

# **get_new_customer_cac**
> NewCustomerCacResponse get_new_customer_cac(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get New Customer Cac

Return Meta spend per customer first seen by the shop.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.new_customer_cac_response import NewCustomerCacResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get New Customer Cac
        api_response = api_instance.get_new_customer_cac(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_new_customer_cac:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_new_customer_cac: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**NewCustomerCacResponse**](NewCustomerCacResponse.md)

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

# **get_profit_true_roas**
> ProfitTrueRoasResponse get_profit_true_roas(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Profit True Roas

Return daily spend returns against shop revenue and contribution margins.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.profit_true_roas_response import ProfitTrueRoasResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Profit True Roas
        api_response = api_instance.get_profit_true_roas(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_profit_true_roas:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_profit_true_roas: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**ProfitTrueRoasResponse**](ProfitTrueRoasResponse.md)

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

# **get_saturation**
> SaturationResponse get_saturation(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Saturation

Return daily reach, click, and frequency signals for saturation analysis.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.saturation_response import SaturationResponse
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
    api_instance = flowhunt.AmICitedMetaApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Saturation
        api_response = api_instance.get_saturation(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedMetaApi->get_saturation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMetaApi->get_saturation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**SaturationResponse**](SaturationResponse.md)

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

