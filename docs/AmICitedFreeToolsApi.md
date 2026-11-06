# flowhunt.AmICitedFreeToolsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_amicited_brand_visibility_run**](AmICitedFreeToolsApi.md#get_amicited_brand_visibility_run) | **GET** /v2/amicited/free-tools/brand-visibility/runs/{run_id} | Get Amicited Brand Visibility Run
[**get_amicited_llms_txt_run**](AmICitedFreeToolsApi.md#get_amicited_llms_txt_run) | **GET** /v2/amicited/free-tools/llms-txt/runs/{run_id} | Get Amicited Llms Txt Run
[**get_amicited_query_fanout_run**](AmICitedFreeToolsApi.md#get_amicited_query_fanout_run) | **GET** /v2/amicited/free-tools/query-fanout/runs/{run_id} | Get Amicited Query Fanout Run
[**get_amicited_site_health_run**](AmICitedFreeToolsApi.md#get_amicited_site_health_run) | **GET** /v2/amicited/free-tools/site-health/runs/{run_id} | Get Amicited Site Health Run
[**get_amicited_watermark_detection_run**](AmICitedFreeToolsApi.md#get_amicited_watermark_detection_run) | **GET** /v2/amicited/free-tools/watermark-detection/runs/{run_id} | Get Amicited Watermark Detection Run
[**get_amicited_watermark_removal_run**](AmICitedFreeToolsApi.md#get_amicited_watermark_removal_run) | **GET** /v2/amicited/free-tools/watermark-removal/runs/{run_id} | Get Amicited Watermark Removal Run
[**start_amicited_brand_visibility_run**](AmICitedFreeToolsApi.md#start_amicited_brand_visibility_run) | **POST** /v2/amicited/free-tools/brand-visibility/runs | Start Amicited Brand Visibility Run
[**start_amicited_llms_txt_run**](AmICitedFreeToolsApi.md#start_amicited_llms_txt_run) | **POST** /v2/amicited/free-tools/llms-txt/runs | Start Amicited Llms Txt Run
[**start_amicited_query_fanout_run**](AmICitedFreeToolsApi.md#start_amicited_query_fanout_run) | **POST** /v2/amicited/free-tools/query-fanout/runs | Start Amicited Query Fanout Run
[**start_amicited_site_health_run**](AmICitedFreeToolsApi.md#start_amicited_site_health_run) | **POST** /v2/amicited/free-tools/site-health/runs | Start Amicited Site Health Run
[**start_amicited_watermark_detection_run**](AmICitedFreeToolsApi.md#start_amicited_watermark_detection_run) | **POST** /v2/amicited/free-tools/watermark-detection/runs | Start Amicited Watermark Detection Run
[**start_amicited_watermark_removal_run**](AmICitedFreeToolsApi.md#start_amicited_watermark_removal_run) | **POST** /v2/amicited/free-tools/watermark-removal/runs | Start Amicited Watermark Removal Run


# **get_amicited_brand_visibility_run**
> AmICitedBrandVisibilityRunResponse get_amicited_brand_visibility_run(run_id, workspace_id)

Get Amicited Brand Visibility Run

Poll a Brand Visibility report.

Returns the same document throughout: ``status`` plus a per-provider
``status`` the client renders as the loading indicator, filling in scores as
each model finishes. 404 once the run's Redis TTL has lapsed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_brand_visibility_run_response import AmICitedBrandVisibilityRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Amicited Brand Visibility Run
        api_response = api_instance.get_amicited_brand_visibility_run(run_id, workspace_id)
        print("The response of AmICitedFreeToolsApi->get_amicited_brand_visibility_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->get_amicited_brand_visibility_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedBrandVisibilityRunResponse**](AmICitedBrandVisibilityRunResponse.md)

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

# **get_amicited_llms_txt_run**
> AmICitedLlmsTxtRunResponse get_amicited_llms_txt_run(run_id, workspace_id)

Get Amicited Llms Txt Run

Poll an llms.txt run; 404 once its Redis TTL has lapsed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_llms_txt_run_response import AmICitedLlmsTxtRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Amicited Llms Txt Run
        api_response = api_instance.get_amicited_llms_txt_run(run_id, workspace_id)
        print("The response of AmICitedFreeToolsApi->get_amicited_llms_txt_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->get_amicited_llms_txt_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedLlmsTxtRunResponse**](AmICitedLlmsTxtRunResponse.md)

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

# **get_amicited_query_fanout_run**
> AmICitedQueryFanOutRunResponse get_amicited_query_fanout_run(run_id, workspace_id)

Get Amicited Query Fanout Run

Poll a Query Fan-Out run; 404 once its Redis TTL has lapsed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_query_fan_out_run_response import AmICitedQueryFanOutRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Amicited Query Fanout Run
        api_response = api_instance.get_amicited_query_fanout_run(run_id, workspace_id)
        print("The response of AmICitedFreeToolsApi->get_amicited_query_fanout_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->get_amicited_query_fanout_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedQueryFanOutRunResponse**](AmICitedQueryFanOutRunResponse.md)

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

# **get_amicited_site_health_run**
> AmICitedSiteHealthRunResponse get_amicited_site_health_run(run_id, workspace_id)

Get Amicited Site Health Run

Poll a Website Health Check; 404 once its Redis TTL has lapsed.

Returns the same document throughout: ``phase`` climbs through the probe's
stages while ``report`` fills in a pillar at a time, so the client can
render a progressing score before the run finishes.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_site_health_run_response import AmICitedSiteHealthRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Amicited Site Health Run
        api_response = api_instance.get_amicited_site_health_run(run_id, workspace_id)
        print("The response of AmICitedFreeToolsApi->get_amicited_site_health_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->get_amicited_site_health_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedSiteHealthRunResponse**](AmICitedSiteHealthRunResponse.md)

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

# **get_amicited_watermark_detection_run**
> AmICitedWatermarkDetectionRunResponse get_amicited_watermark_detection_run(run_id, workspace_id)

Get Amicited Watermark Detection Run

Poll detector-scoped text watermark verification.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_watermark_detection_run_response import AmICitedWatermarkDetectionRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Amicited Watermark Detection Run
        api_response = api_instance.get_amicited_watermark_detection_run(run_id, workspace_id)
        print("The response of AmICitedFreeToolsApi->get_amicited_watermark_detection_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->get_amicited_watermark_detection_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedWatermarkDetectionRunResponse**](AmICitedWatermarkDetectionRunResponse.md)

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

# **get_amicited_watermark_removal_run**
> AmICitedWatermarkRemovalRunResponse get_amicited_watermark_removal_run(run_id, workspace_id)

Get Amicited Watermark Removal Run

Poll a server-configured semantic transformation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_watermark_removal_run_response import AmICitedWatermarkRemovalRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    run_id = 'run_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Amicited Watermark Removal Run
        api_response = api_instance.get_amicited_watermark_removal_run(run_id, workspace_id)
        print("The response of AmICitedFreeToolsApi->get_amicited_watermark_removal_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->get_amicited_watermark_removal_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedWatermarkRemovalRunResponse**](AmICitedWatermarkRemovalRunResponse.md)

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

# **start_amicited_brand_visibility_run**
> AmICitedBrandVisibilityRunResponse start_amicited_brand_visibility_run(workspace_id, am_i_cited_brand_visibility_run_request)

Start Amicited Brand Visibility Run

Start a free AI Brand Visibility report and return it in ``pending``.

The report asks ChatGPT, Gemini and Perplexity the same question about the
website and scores each answer. Poll
``GET /brand-visibility/runs/{run_id}`` for progress and the result; the run
is kept in Redis for an hour and is not stored beyond that.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_brand_visibility_run_request import AmICitedBrandVisibilityRunRequest
from flowhunt.models.am_i_cited_brand_visibility_run_response import AmICitedBrandVisibilityRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_brand_visibility_run_request = flowhunt.AmICitedBrandVisibilityRunRequest() # AmICitedBrandVisibilityRunRequest | 

    try:
        # Start Amicited Brand Visibility Run
        api_response = api_instance.start_amicited_brand_visibility_run(workspace_id, am_i_cited_brand_visibility_run_request)
        print("The response of AmICitedFreeToolsApi->start_amicited_brand_visibility_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->start_amicited_brand_visibility_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_brand_visibility_run_request** | [**AmICitedBrandVisibilityRunRequest**](AmICitedBrandVisibilityRunRequest.md)|  | 

### Return type

[**AmICitedBrandVisibilityRunResponse**](AmICitedBrandVisibilityRunResponse.md)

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

# **start_amicited_llms_txt_run**
> AmICitedLlmsTxtRunResponse start_amicited_llms_txt_run(workspace_id, am_i_cited_llms_txt_run_request)

Start Amicited Llms Txt Run

Start a free llms.txt generation and return it in ``pending``.

Reads the site's robots.txt/sitemap and writes the curated ``llms.txt`` an
AI assistant is meant to read instead of crawling everything. Poll
``GET /llms-txt/runs/{run_id}``; the run is kept in Redis for an hour and is
not stored beyond that.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_llms_txt_run_request import AmICitedLlmsTxtRunRequest
from flowhunt.models.am_i_cited_llms_txt_run_response import AmICitedLlmsTxtRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_llms_txt_run_request = flowhunt.AmICitedLlmsTxtRunRequest() # AmICitedLlmsTxtRunRequest | 

    try:
        # Start Amicited Llms Txt Run
        api_response = api_instance.start_amicited_llms_txt_run(workspace_id, am_i_cited_llms_txt_run_request)
        print("The response of AmICitedFreeToolsApi->start_amicited_llms_txt_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->start_amicited_llms_txt_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_llms_txt_run_request** | [**AmICitedLlmsTxtRunRequest**](AmICitedLlmsTxtRunRequest.md)|  | 

### Return type

[**AmICitedLlmsTxtRunResponse**](AmICitedLlmsTxtRunResponse.md)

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

# **start_amicited_query_fanout_run**
> AmICitedQueryFanOutRunResponse start_amicited_query_fanout_run(workspace_id, am_i_cited_query_fan_out_run_request)

Start Amicited Query Fanout Run

Start a free ChatGPT Query Fan-Out and return it in ``pending``.

Expands one seed query into the sub-queries an AI assistant would run behind
it, each tagged with a category. Poll
``GET /query-fanout/runs/{run_id}``; the run is kept in Redis for an hour and
is not stored beyond that.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_query_fan_out_run_request import AmICitedQueryFanOutRunRequest
from flowhunt.models.am_i_cited_query_fan_out_run_response import AmICitedQueryFanOutRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_query_fan_out_run_request = flowhunt.AmICitedQueryFanOutRunRequest() # AmICitedQueryFanOutRunRequest | 

    try:
        # Start Amicited Query Fanout Run
        api_response = api_instance.start_amicited_query_fanout_run(workspace_id, am_i_cited_query_fan_out_run_request)
        print("The response of AmICitedFreeToolsApi->start_amicited_query_fanout_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->start_amicited_query_fanout_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_query_fan_out_run_request** | [**AmICitedQueryFanOutRunRequest**](AmICitedQueryFanOutRunRequest.md)|  | 

### Return type

[**AmICitedQueryFanOutRunResponse**](AmICitedQueryFanOutRunResponse.md)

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

# **start_amicited_site_health_run**
> AmICitedSiteHealthRunResponse start_amicited_site_health_run(workspace_id, am_i_cited_site_health_run_request)

Start Amicited Site Health Run

Start a free Website Health Check and return it in ``pending``.

Measures speed, crawlability, AI readability and reliability from a small
page sample, robots.txt, sitemap.xml, llms.txt and Chrome UX Report field
data, then scores the site and ranks the fixes worth doing first. Poll
``GET /site-health/runs/{run_id}``; the run is kept in Redis for an hour
and is not stored beyond that.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_site_health_run_request import AmICitedSiteHealthRunRequest
from flowhunt.models.am_i_cited_site_health_run_response import AmICitedSiteHealthRunResponse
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_site_health_run_request = flowhunt.AmICitedSiteHealthRunRequest() # AmICitedSiteHealthRunRequest | 

    try:
        # Start Amicited Site Health Run
        api_response = api_instance.start_amicited_site_health_run(workspace_id, am_i_cited_site_health_run_request)
        print("The response of AmICitedFreeToolsApi->start_amicited_site_health_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->start_amicited_site_health_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_site_health_run_request** | [**AmICitedSiteHealthRunRequest**](AmICitedSiteHealthRunRequest.md)|  | 

### Return type

[**AmICitedSiteHealthRunResponse**](AmICitedSiteHealthRunResponse.md)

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

# **start_amicited_watermark_detection_run**
> AmICitedWatermarkDetectionRunResponse start_amicited_watermark_detection_run(workspace_id, am_i_cited_watermark_run_request)

Start Amicited Watermark Detection Run

Start detector-scoped text watermark verification.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_watermark_detection_run_response import AmICitedWatermarkDetectionRunResponse
from flowhunt.models.am_i_cited_watermark_run_request import AmICitedWatermarkRunRequest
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_watermark_run_request = flowhunt.AmICitedWatermarkRunRequest() # AmICitedWatermarkRunRequest | 

    try:
        # Start Amicited Watermark Detection Run
        api_response = api_instance.start_amicited_watermark_detection_run(workspace_id, am_i_cited_watermark_run_request)
        print("The response of AmICitedFreeToolsApi->start_amicited_watermark_detection_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->start_amicited_watermark_detection_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_watermark_run_request** | [**AmICitedWatermarkRunRequest**](AmICitedWatermarkRunRequest.md)|  | 

### Return type

[**AmICitedWatermarkDetectionRunResponse**](AmICitedWatermarkDetectionRunResponse.md)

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

# **start_amicited_watermark_removal_run**
> AmICitedWatermarkRemovalRunResponse start_amicited_watermark_removal_run(workspace_id, am_i_cited_watermark_run_request)

Start Amicited Watermark Removal Run

Start a server-configured, reviewable semantic transformation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_watermark_removal_run_response import AmICitedWatermarkRemovalRunResponse
from flowhunt.models.am_i_cited_watermark_run_request import AmICitedWatermarkRunRequest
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
    api_instance = flowhunt.AmICitedFreeToolsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_watermark_run_request = flowhunt.AmICitedWatermarkRunRequest() # AmICitedWatermarkRunRequest | 

    try:
        # Start Amicited Watermark Removal Run
        api_response = api_instance.start_amicited_watermark_removal_run(workspace_id, am_i_cited_watermark_run_request)
        print("The response of AmICitedFreeToolsApi->start_amicited_watermark_removal_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedFreeToolsApi->start_amicited_watermark_removal_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_watermark_run_request** | [**AmICitedWatermarkRunRequest**](AmICitedWatermarkRunRequest.md)|  | 

### Return type

[**AmICitedWatermarkRemovalRunResponse**](AmICitedWatermarkRemovalRunResponse.md)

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

