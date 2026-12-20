# flowhunt.AmICitedDecayApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_decay_attribution**](AmICitedDecayApi.md#get_decay_attribution) | **GET** /v2/amicited/decay/attribution | Get Decay Attribution


# **get_decay_attribution**
> AmICitedDecayResponse get_decay_attribution(workspace_id, domain_id, current_start, current_end, prior_start, prior_end, filter=filter, altitude=altitude, direction=direction, min_impressions=min_impressions, min_abs_delta_clicks=min_abs_delta_clicks, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Decay Attribution

Split each row's click change into position, demand and click-through.

Every decomposed row's components sum exactly to its click delta, and the
site totals sum exactly to the site's, with the new, lost and unattributed
clicks reported as their own lines rather than absorbed. Expected
click-through comes from this workspace's own fitted curve, one snapshot
applied to both periods; a workspace with no fit gets demand against the
total click-through change and is told so. Incomparable periods are refused
with a 400 rather than answered.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_decay_response import AmICitedDecayResponse
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.decay_altitude import DecayAltitude
from flowhunt.models.decay_direction import DecayDirection
from flowhunt.models.decay_sort import DecaySort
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
    api_instance = flowhunt.AmICitedDecayApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    current_start = '2013-10-20' # date | 
    current_end = '2013-10-20' # date | 
    prior_start = '2013-10-20' # date | 
    prior_end = '2013-10-20' # date | 
    filter = ['filter_example'] # List[str] |  (optional)
    altitude = flowhunt.DecayAltitude() # DecayAltitude |  (optional)
    direction = flowhunt.DecayDirection() # DecayDirection |  (optional)
    min_impressions = 100 # int |  (optional) (default to 100)
    min_abs_delta_clicks = 0 # int |  (optional) (default to 0)
    sort_by = flowhunt.DecaySort() # DecaySort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Decay Attribution
        api_response = api_instance.get_decay_attribution(workspace_id, domain_id, current_start, current_end, prior_start, prior_end, filter=filter, altitude=altitude, direction=direction, min_impressions=min_impressions, min_abs_delta_clicks=min_abs_delta_clicks, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedDecayApi->get_decay_attribution:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDecayApi->get_decay_attribution: %s\n" % e)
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
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **altitude** | [**DecayAltitude**](.md)|  | [optional] 
 **direction** | [**DecayDirection**](.md)|  | [optional] 
 **min_impressions** | **int**|  | [optional] [default to 100]
 **min_abs_delta_clicks** | **int**|  | [optional] [default to 0]
 **sort_by** | [**DecaySort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**AmICitedDecayResponse**](AmICitedDecayResponse.md)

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

