# flowhunt.AmICitedLocalResultsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**submit_amicited_local_results**](AmICitedLocalResultsApi.md#submit_amicited_local_results) | **POST** /v2/amicited/local-results | Submit Amicited Local Results


# **submit_amicited_local_results**
> AmICitedLocalResultsSubmitResponse submit_amicited_local_results(workspace_id, am_i_cited_local_results_submit_request)

Submit Amicited Local Results

Upload a batch of locally checked AI answers for one domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_local_results_submit_request import AmICitedLocalResultsSubmitRequest
from flowhunt.models.am_i_cited_local_results_submit_response import AmICitedLocalResultsSubmitResponse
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
    api_instance = flowhunt.AmICitedLocalResultsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_local_results_submit_request = flowhunt.AmICitedLocalResultsSubmitRequest() # AmICitedLocalResultsSubmitRequest | 

    try:
        # Submit Amicited Local Results
        api_response = api_instance.submit_amicited_local_results(workspace_id, am_i_cited_local_results_submit_request)
        print("The response of AmICitedLocalResultsApi->submit_amicited_local_results:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLocalResultsApi->submit_amicited_local_results: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_local_results_submit_request** | [**AmICitedLocalResultsSubmitRequest**](AmICitedLocalResultsSubmitRequest.md)|  | 

### Return type

[**AmICitedLocalResultsSubmitResponse**](AmICitedLocalResultsSubmitResponse.md)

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

