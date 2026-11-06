# flowhunt.AmICitedRankingsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_rankings_meta**](AmICitedRankingsApi.md#get_rankings_meta) | **GET** /v2/public/amicited/rankings/meta | Get Rankings Meta
[**get_rankings_report**](AmICitedRankingsApi.md#get_rankings_report) | **GET** /v2/public/amicited/rankings/{week}/{report}/{engine}/{category}/{intent}/{period} | Get Rankings Report


# **get_rankings_meta**
> RankingsMetaResponse get_rankings_meta()

Get Rankings Meta

The catalogue, the published weeks and every publication threshold.

### Example


```python
import flowhunt
from flowhunt.models.rankings_meta_response import RankingsMetaResponse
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
    api_instance = flowhunt.AmICitedRankingsApi(api_client)

    try:
        # Get Rankings Meta
        api_response = api_instance.get_rankings_meta()
        print("The response of AmICitedRankingsApi->get_rankings_meta:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedRankingsApi->get_rankings_meta: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**RankingsMetaResponse**](RankingsMetaResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_rankings_report**
> RankingsReportResponse get_rankings_report(week, report, engine, category, intent, period)

Get Rankings Report

One report for one split and period of a published week.

``week`` is ``latest`` or an ISO week such as ``2026-W42``; ``all`` stands
for "not split" in the engine, category and intent segments.

### Example


```python
import flowhunt
from flowhunt.models.rankings_report_response import RankingsReportResponse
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
    api_instance = flowhunt.AmICitedRankingsApi(api_client)
    week = 'week_example' # str | 
    report = 'report_example' # str | 
    engine = 'engine_example' # str | 
    category = 'category_example' # str | 
    intent = 'intent_example' # str | 
    period = 'period_example' # str | 

    try:
        # Get Rankings Report
        api_response = api_instance.get_rankings_report(week, report, engine, category, intent, period)
        print("The response of AmICitedRankingsApi->get_rankings_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedRankingsApi->get_rankings_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **week** | **str**|  | 
 **report** | **str**|  | 
 **engine** | **str**|  | 
 **category** | **str**|  | 
 **intent** | **str**|  | 
 **period** | **str**|  | 

### Return type

[**RankingsReportResponse**](RankingsReportResponse.md)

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

