# flowhunt.AmICitedCampaignDiagnosticsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_campaign_diagnostics**](AmICitedCampaignDiagnosticsApi.md#get_campaign_diagnostics) | **GET** /v2/amicited/campaign-diagnostics | Get Campaign Diagnostics


# **get_campaign_diagnostics**
> AmICitedCampaignDiagnosticsResponse get_campaign_diagnostics(workspace_id, domain_id, start_date, end_date, metric=metric, ad_platform=ad_platform, target_cpa_micros=target_cpa_micros)

Get Campaign Diagnostics

Return which campaigns to scale, keep testing or stop, with the evidence.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_campaign_diagnostics_response import AmICitedCampaignDiagnosticsResponse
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
    api_instance = flowhunt.AmICitedCampaignDiagnosticsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    metric = 'metric_example' # str | Count shop orders attributed to the campaign, GA4 last-touch conversions of tracked visits (both comparable across platforms), or the platform's own reported conversions. Omitted: the first of these that has acquisitions in the window (optional)
    ad_platform = 'ad_platform_example' # str | Limit the cohort to one platform. Platform conversions always use one platform; without this, the one that spent the most (optional)
    target_cpa_micros = 56 # int | Target cost per acquisition in reporting-currency micros; the cohort's average CPA when omitted (optional)

    try:
        # Get Campaign Diagnostics
        api_response = api_instance.get_campaign_diagnostics(workspace_id, domain_id, start_date, end_date, metric=metric, ad_platform=ad_platform, target_cpa_micros=target_cpa_micros)
        print("The response of AmICitedCampaignDiagnosticsApi->get_campaign_diagnostics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCampaignDiagnosticsApi->get_campaign_diagnostics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **metric** | **str**| Count shop orders attributed to the campaign, GA4 last-touch conversions of tracked visits (both comparable across platforms), or the platform&#39;s own reported conversions. Omitted: the first of these that has acquisitions in the window | [optional] 
 **ad_platform** | **str**| Limit the cohort to one platform. Platform conversions always use one platform; without this, the one that spent the most | [optional] 
 **target_cpa_micros** | **int**| Target cost per acquisition in reporting-currency micros; the cohort&#39;s average CPA when omitted | [optional] 

### Return type

[**AmICitedCampaignDiagnosticsResponse**](AmICitedCampaignDiagnosticsResponse.md)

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

