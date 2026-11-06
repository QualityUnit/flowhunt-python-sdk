# flowhunt.AmICitedWaterfallApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_click_waterfall**](AmICitedWaterfallApi.md#get_click_waterfall) | **GET** /v2/amicited/waterfall/clicks | Get Click Waterfall


# **get_click_waterfall**
> AmICitedClickWaterfallResponse get_click_waterfall(workspace_id, domain_id, current_start, current_end, prior_start, prior_end, altitude=altitude, contributor_limit=contributor_limit, contributor_offset=contributor_offset, search=search, filter=filter, intent=intent, organic_only=organic_only)

Get Click Waterfall

Decompose the organic click change between two comparable periods.

Every query, page or directory is classified as new, improved, declined or
lost, plus an explicit unattributed bucket carrying the clicks Search
Console reports but will not name. The buckets sum exactly to the net
change; incomparable periods are refused with a 400 rather than answered.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_click_waterfall_response import AmICitedClickWaterfallResponse
from flowhunt.models.waterfall_altitude import WaterfallAltitude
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
    api_instance = flowhunt.AmICitedWaterfallApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    current_start = '2013-10-20' # date | 
    current_end = '2013-10-20' # date | 
    prior_start = '2013-10-20' # date | 
    prior_end = '2013-10-20' # date | 
    altitude = flowhunt.WaterfallAltitude() # WaterfallAltitude |  (optional)
    contributor_limit = 10 # int |  (optional) (default to 10)
    contributor_offset = 0 # int |  (optional) (default to 0)
    search = 'search_example' # str |  (optional)
    filter = ['filter_example'] # List[str] |  (optional)
    intent = 'intent_example' # str |  (optional)
    organic_only = False # bool | Count organic search clicks only, without paid search-term clicks (optional) (default to False)

    try:
        # Get Click Waterfall
        api_response = api_instance.get_click_waterfall(workspace_id, domain_id, current_start, current_end, prior_start, prior_end, altitude=altitude, contributor_limit=contributor_limit, contributor_offset=contributor_offset, search=search, filter=filter, intent=intent, organic_only=organic_only)
        print("The response of AmICitedWaterfallApi->get_click_waterfall:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedWaterfallApi->get_click_waterfall: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **current_start** | **date**|  | 
 **current_end** | **date**|  | 
 **prior_start** | **date**|  | 
 **prior_end** | **date**|  | 
 **altitude** | [**WaterfallAltitude**](.md)|  | [optional] 
 **contributor_limit** | **int**|  | [optional] [default to 10]
 **contributor_offset** | **int**|  | [optional] [default to 0]
 **search** | **str**|  | [optional] 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **intent** | **str**|  | [optional] 
 **organic_only** | **bool**| Count organic search clicks only, without paid search-term clicks | [optional] [default to False]

### Return type

[**AmICitedClickWaterfallResponse**](AmICitedClickWaterfallResponse.md)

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

