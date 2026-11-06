# flowhunt.AmICitedAnnotationReportsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_annotation_report_ledger**](AmICitedAnnotationReportsApi.md#get_annotation_report_ledger) | **GET** /v2/amicited/annotation-reports/ledger | Get Annotation Report Ledger
[**get_annotation_report_rollups**](AmICitedAnnotationReportsApi.md#get_annotation_report_rollups) | **GET** /v2/amicited/annotation-reports/rollups | Get Annotation Report Rollups
[**get_annotation_report_summary**](AmICitedAnnotationReportsApi.md#get_annotation_report_summary) | **GET** /v2/amicited/annotation-reports/summary | Get Annotation Report Summary


# **get_annotation_report_ledger**
> AnnotationReportLedgerResponse get_annotation_report_ledger(workspace_id, domain_id, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to, dimension=dimension, bucket=bucket, page=page, page_size=page_size)

Get Annotation Report Ledger

Return one active-annotation ledger page with persisted evaluator evidence.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_report_ledger_response import AnnotationReportLedgerResponse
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
    api_instance = flowhunt.AmICitedAnnotationReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    event_from = '2013-10-20' # date | Annotation event date from (optional)
    event_to = '2013-10-20' # date | Annotation event date through (optional)
    evaluate_from = '2013-10-20' # date | Checkpoint date from (optional)
    evaluate_to = '2013-10-20' # date | Checkpoint date through (optional)
    dimension = 'dimension_example' # str | Roll-up drill-down dimension (optional)
    bucket = 'bucket_example' # str | Roll-up drill-down bucket key (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # Get Annotation Report Ledger
        api_response = api_instance.get_annotation_report_ledger(workspace_id, domain_id, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to, dimension=dimension, bucket=bucket, page=page, page_size=page_size)
        print("The response of AmICitedAnnotationReportsApi->get_annotation_report_ledger:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationReportsApi->get_annotation_report_ledger: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **event_from** | **date**| Annotation event date from | [optional] 
 **event_to** | **date**| Annotation event date through | [optional] 
 **evaluate_from** | **date**| Checkpoint date from | [optional] 
 **evaluate_to** | **date**| Checkpoint date through | [optional] 
 **dimension** | **str**| Roll-up drill-down dimension | [optional] 
 **bucket** | **str**| Roll-up drill-down bucket key | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**AnnotationReportLedgerResponse**](AnnotationReportLedgerResponse.md)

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

# **get_annotation_report_rollups**
> AnnotationReportRollupsResponse get_annotation_report_rollups(dimension, workspace_id, domain_id, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to)

Get Annotation Report Rollups

Return historical outcome counts grouped by the requested dimension.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_report_rollups_response import AnnotationReportRollupsResponse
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
    api_instance = flowhunt.AmICitedAnnotationReportsApi(api_client)
    dimension = 'dimension_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    event_from = '2013-10-20' # date | Annotation event date from (optional)
    event_to = '2013-10-20' # date | Annotation event date through (optional)
    evaluate_from = '2013-10-20' # date | Checkpoint date from (optional)
    evaluate_to = '2013-10-20' # date | Checkpoint date through (optional)

    try:
        # Get Annotation Report Rollups
        api_response = api_instance.get_annotation_report_rollups(dimension, workspace_id, domain_id, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to)
        print("The response of AmICitedAnnotationReportsApi->get_annotation_report_rollups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationReportsApi->get_annotation_report_rollups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dimension** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **event_from** | **date**| Annotation event date from | [optional] 
 **event_to** | **date**| Annotation event date through | [optional] 
 **evaluate_from** | **date**| Checkpoint date from | [optional] 
 **evaluate_to** | **date**| Checkpoint date through | [optional] 

### Return type

[**AnnotationReportRollupsResponse**](AnnotationReportRollupsResponse.md)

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

# **get_annotation_report_summary**
> AnnotationReportSummaryResponse get_annotation_report_summary(workspace_id, domain_id, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to)

Get Annotation Report Summary

Return historical outcome counts selected by event and/or checkpoint dates.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_report_summary_response import AnnotationReportSummaryResponse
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
    api_instance = flowhunt.AmICitedAnnotationReportsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    event_from = '2013-10-20' # date | Annotation event date from (optional)
    event_to = '2013-10-20' # date | Annotation event date through (optional)
    evaluate_from = '2013-10-20' # date | Checkpoint date from (optional)
    evaluate_to = '2013-10-20' # date | Checkpoint date through (optional)

    try:
        # Get Annotation Report Summary
        api_response = api_instance.get_annotation_report_summary(workspace_id, domain_id, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to)
        print("The response of AmICitedAnnotationReportsApi->get_annotation_report_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationReportsApi->get_annotation_report_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **event_from** | **date**| Annotation event date from | [optional] 
 **event_to** | **date**| Annotation event date through | [optional] 
 **evaluate_from** | **date**| Checkpoint date from | [optional] 
 **evaluate_to** | **date**| Checkpoint date through | [optional] 

### Return type

[**AnnotationReportSummaryResponse**](AnnotationReportSummaryResponse.md)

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

