# flowhunt.AmICitedContentScoresApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**export_content_score**](AmICitedContentScoresApi.md#export_content_score) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/export | Export Content Score
[**get_content_score**](AmICitedContentScoresApi.md#get_content_score) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id} | Get Content Score
[**get_content_score_signals**](AmICitedContentScoresApi.md#get_content_score_signals) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/signals | Get Content Score Signals
[**list_content_scores**](AmICitedContentScoresApi.md#list_content_scores) | **GET** /v2/amicited/domains/{domain_id}/content-scores | List Content Scores
[**request_content_score**](AmICitedContentScoresApi.md#request_content_score) | **POST** /v2/amicited/domains/{domain_id}/content-scores | Request Content Score


# **export_content_score**
> export_content_score(domain_id, score_id, workspace_id, format)

Export Content Score

Download a finished score as Markdown or PDF.

Filenames follow the article export: RFC 5987 ``filename*`` for non-ASCII
keywords, with an ASCII ``filename`` fallback that keeps the extension.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.content_score_export_format import ContentScoreExportFormat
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
    api_instance = flowhunt.AmICitedContentScoresApi(api_client)
    domain_id = 'domain_id_example' # str | 
    score_id = 'score_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    format = flowhunt.ContentScoreExportFormat() # ContentScoreExportFormat | Export format: markdown or pdf

    try:
        # Export Content Score
        api_instance.export_content_score(domain_id, score_id, workspace_id, format)
    except Exception as e:
        print("Exception when calling AmICitedContentScoresApi->export_content_score: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **score_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **format** | [**ContentScoreExportFormat**](.md)| Export format: markdown or pdf | 

### Return type

void (empty response body)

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

# **get_content_score**
> ContentScoreSchema get_content_score(domain_id, score_id, workspace_id, include_signal_comparison=include_signal_comparison)

Get Content Score

One score and, once finished, its result.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.content_score_schema import ContentScoreSchema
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
    api_instance = flowhunt.AmICitedContentScoresApi(api_client)
    domain_id = 'domain_id_example' # str | 
    score_id = 'score_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    include_signal_comparison = True # bool |  (optional) (default to True)

    try:
        # Get Content Score
        api_response = api_instance.get_content_score(domain_id, score_id, workspace_id, include_signal_comparison=include_signal_comparison)
        print("The response of AmICitedContentScoresApi->get_content_score:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedContentScoresApi->get_content_score: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **score_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **include_signal_comparison** | **bool**|  | [optional] [default to True]

### Return type

[**ContentScoreSchema**](ContentScoreSchema.md)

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

# **get_content_score_signals**
> ContentScoreSignalsResponse get_content_score_signals(domain_id, score_id, workspace_id, limit=limit, offset=offset)

Get Content Score Signals

Read explained scoring signals in pages, preserving source/value alignment.

Consumer: the read-only get_content_score_signals MCP tool. Dashboard
consumers continue using the complete detail response by default.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.content_score_signals_response import ContentScoreSignalsResponse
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
    api_instance = flowhunt.AmICitedContentScoresApi(api_client)
    domain_id = 'domain_id_example' # str | 
    score_id = 'score_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 25 # int |  (optional) (default to 25)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # Get Content Score Signals
        api_response = api_instance.get_content_score_signals(domain_id, score_id, workspace_id, limit=limit, offset=offset)
        print("The response of AmICitedContentScoresApi->get_content_score_signals:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedContentScoresApi->get_content_score_signals: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **score_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 25]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**ContentScoreSignalsResponse**](ContentScoreSignalsResponse.md)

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

# **list_content_scores**
> ContentScoresResponse list_content_scores(domain_id, workspace_id, limit=limit, offset=offset, article_id=article_id)

List Content Scores

The domain's content scores, newest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.content_scores_response import ContentScoresResponse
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
    api_instance = flowhunt.AmICitedContentScoresApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    article_id = 'article_id_example' # str | Only the scores of this article's text. (optional)

    try:
        # List Content Scores
        api_response = api_instance.list_content_scores(domain_id, workspace_id, limit=limit, offset=offset, article_id=article_id)
        print("The response of AmICitedContentScoresApi->list_content_scores:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedContentScoresApi->list_content_scores: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **article_id** | **str**| Only the scores of this article&#39;s text. | [optional] 

### Return type

[**ContentScoresResponse**](ContentScoresResponse.md)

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

# **request_content_score**
> ContentScoreSchema request_content_score(domain_id, workspace_id, content_score_request)

Request Content Score

Start scoring a page or draft; poll the returned score until it is done.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.content_score_request import ContentScoreRequest
from flowhunt.models.content_score_schema import ContentScoreSchema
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
    api_instance = flowhunt.AmICitedContentScoresApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    content_score_request = flowhunt.ContentScoreRequest() # ContentScoreRequest | 

    try:
        # Request Content Score
        api_response = api_instance.request_content_score(domain_id, workspace_id, content_score_request)
        print("The response of AmICitedContentScoresApi->request_content_score:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedContentScoresApi->request_content_score: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **content_score_request** | [**ContentScoreRequest**](ContentScoreRequest.md)|  | 

### Return type

[**ContentScoreSchema**](ContentScoreSchema.md)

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

