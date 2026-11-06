# flowhunt.AmICitedAdsRadarApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_ads_radar**](AmICitedAdsRadarApi.md#get_ads_radar) | **GET** /v2/amicited/analytics/ad-radar | Get Ads Radar


# **get_ads_radar**
> AmICitedAdsRadarResponse get_ads_radar(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id)

Get Ads Radar

The Ads radar report: the sponsored placements AI answers carried for the
domain's tracked prompts, as headline counts against the previous window,
ads per day, and the most shown ads and advertisers.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ads_radar_response import AmICitedAdsRadarResponse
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
    api_instance = flowhunt.AmICitedAdsRadarApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to report on
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Restrict every figure to the answers of one AI engine (e.g. 'chatgpt'). Omit for all engines. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. (optional)

    try:
        # Get Ads Radar
        api_response = api_instance.get_ads_radar(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id)
        print("The response of AmICitedAdsRadarApi->get_ads_radar:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAdsRadarApi->get_ads_radar: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to report on | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Restrict every figure to the answers of one AI engine (e.g. &#39;chatgpt&#39;). Omit for all engines. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | [optional] 

### Return type

[**AmICitedAdsRadarResponse**](AmICitedAdsRadarResponse.md)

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

