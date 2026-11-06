# flowhunt.AmICitedLinkedInApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_audience**](AmICitedLinkedInApi.md#get_audience) | **GET** /v2/amicited/linkedin-platform/audience | Get Audience
[**get_budgets**](AmICitedLinkedInApi.md#get_budgets) | **GET** /v2/amicited/linkedin-platform/budgets | Get Budgets
[**get_campaign_groups**](AmICitedLinkedInApi.md#get_campaign_groups) | **GET** /v2/amicited/linkedin-platform/campaign-groups | Get Campaign Groups
[**get_companies**](AmICitedLinkedInApi.md#get_companies) | **GET** /v2/amicited/linkedin-platform/companies | Get Companies
[**get_conversions**](AmICitedLinkedInApi.md#get_conversions) | **GET** /v2/amicited/linkedin-platform/conversions | Get Conversions
[**get_cost_trends**](AmICitedLinkedInApi.md#get_cost_trends) | **GET** /v2/amicited/linkedin-platform/cost-trends | Get Cost Trends
[**get_creatives**](AmICitedLinkedInApi.md#get_creatives) | **GET** /v2/amicited/linkedin-platform/creatives | Get Creatives
[**get_frequency**](AmICitedLinkedInApi.md#get_frequency) | **GET** /v2/amicited/linkedin-platform/frequency | Get Frequency
[**get_linkedin_campaigns**](AmICitedLinkedInApi.md#get_linkedin_campaigns) | **GET** /v2/amicited/linkedin-platform/campaigns | Get Linkedin Campaigns
[**get_linkedin_performance**](AmICitedLinkedInApi.md#get_linkedin_performance) | **GET** /v2/amicited/linkedin-platform/performance | Get Linkedin Performance
[**get_movers**](AmICitedLinkedInApi.md#get_movers) | **GET** /v2/amicited/linkedin-platform/movers | Get Movers
[**get_pacing**](AmICitedLinkedInApi.md#get_pacing) | **GET** /v2/amicited/linkedin-platform/pacing | Get Pacing
[**get_restatement**](AmICitedLinkedInApi.md#get_restatement) | **GET** /v2/amicited/linkedin-platform/restatement | Get Restatement
[**get_weekday**](AmICitedLinkedInApi.md#get_weekday) | **GET** /v2/amicited/linkedin-platform/weekday | Get Weekday


# **get_audience**
> LinkedInAudienceResponse get_audience(workspace_id, domain_id, start_date, end_date, pivot, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Audience

Return LinkedIn audience segments for the selected pivot.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_audience_response import LinkedInAudienceResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    pivot = 'pivot_example' # str | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Audience
        api_response = api_instance.get_audience(workspace_id, domain_id, start_date, end_date, pivot, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_audience:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_audience: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start_date** | **date**|  | 
 **end_date** | **date**|  | 
 **pivot** | **str**|  | 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 
 **campaign_id** | **str**|  | [optional] 

### Return type

[**LinkedInAudienceResponse**](LinkedInAudienceResponse.md)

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

# **get_budgets**
> LinkedInBudgetsResponse get_budgets(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Budgets

Return LinkedIn campaign and campaign-group budget health.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_budgets_response import LinkedInBudgetsResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Budgets
        api_response = api_instance.get_budgets(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_budgets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_budgets: %s\n" % e)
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

[**LinkedInBudgetsResponse**](LinkedInBudgetsResponse.md)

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

# **get_campaign_groups**
> LinkedInCampaignGroupsResponse get_campaign_groups(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Campaign Groups

Return LinkedIn campaign groups ranked by spend.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_campaign_groups_response import LinkedInCampaignGroupsResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Campaign Groups
        api_response = api_instance.get_campaign_groups(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_campaign_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_campaign_groups: %s\n" % e)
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

[**LinkedInCampaignGroupsResponse**](LinkedInCampaignGroupsResponse.md)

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

# **get_companies**
> LinkedInCompaniesResponse get_companies(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Companies

Return LinkedIn company engagement.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_companies_response import LinkedInCompaniesResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Companies
        api_response = api_instance.get_companies(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_companies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_companies: %s\n" % e)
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

[**LinkedInCompaniesResponse**](LinkedInCompaniesResponse.md)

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

# **get_conversions**
> LinkedInConversionsResponse get_conversions(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Conversions

Return LinkedIn platform-reported conversion efficiency.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_conversions_response import LinkedInConversionsResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Conversions
        api_response = api_instance.get_conversions(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_conversions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_conversions: %s\n" % e)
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

[**LinkedInConversionsResponse**](LinkedInConversionsResponse.md)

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

# **get_cost_trends**
> LinkedInCostTrendsResponse get_cost_trends(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Cost Trends

Return monthly LinkedIn delivery costs and exchange-rate effects.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_cost_trends_response import LinkedInCostTrendsResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Cost Trends
        api_response = api_instance.get_cost_trends(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_cost_trends:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_cost_trends: %s\n" % e)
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

[**LinkedInCostTrendsResponse**](LinkedInCostTrendsResponse.md)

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

# **get_creatives**
> LinkedInCreativesResponse get_creatives(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Creatives

Return LinkedIn creatives with fatigue signals.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_creatives_response import LinkedInCreativesResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Creatives
        api_response = api_instance.get_creatives(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_creatives:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_creatives: %s\n" % e)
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

[**LinkedInCreativesResponse**](LinkedInCreativesResponse.md)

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

# **get_frequency**
> LinkedInFrequencyResponse get_frequency(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, window_days=window_days)

Get Frequency

Return rolling LinkedIn reach frequency and audience penetration.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_frequency_response import LinkedInFrequencyResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)
    window_days = 30 # int |  (optional) (default to 30)

    try:
        # Get Frequency
        api_response = api_instance.get_frequency(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id, window_days=window_days)
        print("The response of AmICitedLinkedInApi->get_frequency:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_frequency: %s\n" % e)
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
 **window_days** | **int**|  | [optional] [default to 30]

### Return type

[**LinkedInFrequencyResponse**](LinkedInFrequencyResponse.md)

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

# **get_linkedin_campaigns**
> LinkedInCampaignsResponse get_linkedin_campaigns(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Linkedin Campaigns

Return LinkedIn campaigns ranked by spend.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_campaigns_response import LinkedInCampaignsResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Linkedin Campaigns
        api_response = api_instance.get_linkedin_campaigns(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_linkedin_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_linkedin_campaigns: %s\n" % e)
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

[**LinkedInCampaignsResponse**](LinkedInCampaignsResponse.md)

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

# **get_linkedin_performance**
> LinkedInPerformanceResponse get_linkedin_performance(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Linkedin Performance

Return LinkedIn Ads spend and delivery day by day.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_performance_response import LinkedInPerformanceResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Linkedin Performance
        api_response = api_instance.get_linkedin_performance(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_linkedin_performance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_linkedin_performance: %s\n" % e)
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

[**LinkedInPerformanceResponse**](LinkedInPerformanceResponse.md)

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

# **get_movers**
> LinkedInMoversResponse get_movers(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Movers

Return campaign-group movement against the previous window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_movers_response import LinkedInMoversResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Movers
        api_response = api_instance.get_movers(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_movers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_movers: %s\n" % e)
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

[**LinkedInMoversResponse**](LinkedInMoversResponse.md)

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

# **get_pacing**
> LinkedInPacingResponse get_pacing(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Pacing

Return monthly LinkedIn delivery pace and current-month projection.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_pacing_response import LinkedInPacingResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Pacing
        api_response = api_instance.get_pacing(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_pacing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_pacing: %s\n" % e)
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

[**LinkedInPacingResponse**](LinkedInPacingResponse.md)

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

# **get_restatement**
> LinkedInRestatementResponse get_restatement(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Restatement

Return LinkedIn conversion restatement maturity.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_restatement_response import LinkedInRestatementResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Restatement
        api_response = api_instance.get_restatement(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_restatement:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_restatement: %s\n" % e)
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

[**LinkedInRestatementResponse**](LinkedInRestatementResponse.md)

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

# **get_weekday**
> LinkedInWeekdayResponse get_weekday(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)

Get Weekday

Return LinkedIn delivery and conversions by ISO weekday.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.linked_in_weekday_response import LinkedInWeekdayResponse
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
    api_instance = flowhunt.AmICitedLinkedInApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start_date = '2013-10-20' # date | 
    end_date = '2013-10-20' # date | 
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)
    campaign_id = 'campaign_id_example' # str |  (optional)

    try:
        # Get Weekday
        api_response = api_instance.get_weekday(workspace_id, domain_id, start_date, end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, campaign_id=campaign_id)
        print("The response of AmICitedLinkedInApi->get_weekday:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkedInApi->get_weekday: %s\n" % e)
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

[**LinkedInWeekdayResponse**](LinkedInWeekdayResponse.md)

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

