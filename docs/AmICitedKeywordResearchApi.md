# flowhunt.AmICitedKeywordResearchApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_keyword_research_history_item**](AmICitedKeywordResearchApi.md#get_keyword_research_history_item) | **GET** /v2/amicited/keyword-research/history/{search_id} | Get Keyword Research History Item
[**list_keyword_research_history**](AmICitedKeywordResearchApi.md#list_keyword_research_history) | **GET** /v2/amicited/keyword-research/history | List Keyword Research History
[**search_keywords**](AmICitedKeywordResearchApi.md#search_keywords) | **POST** /v2/amicited/keyword-research/search | Search Keywords
[**suggest_seed_keywords**](AmICitedKeywordResearchApi.md#suggest_seed_keywords) | **POST** /v2/amicited/keyword-research/seed-suggestions | Suggest Seed Keywords


# **get_keyword_research_history_item**
> KeywordResearchResultResponse get_keyword_research_history_item(search_id, workspace_id, domain_id)

Get Keyword Research History Item

Return one of the caller's past searches with its rows.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_research_result_response import KeywordResearchResultResponse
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
    api_instance = flowhunt.AmICitedKeywordResearchApi(api_client)
    search_id = 'search_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Keyword Research History Item
        api_response = api_instance.get_keyword_research_history_item(search_id, workspace_id, domain_id)
        print("The response of AmICitedKeywordResearchApi->get_keyword_research_history_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordResearchApi->get_keyword_research_history_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**KeywordResearchResultResponse**](KeywordResearchResultResponse.md)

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

# **list_keyword_research_history**
> KeywordResearchHistoryResponse list_keyword_research_history(workspace_id, domain_id)

List Keyword Research History

Return the caller's latest searches on the domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_research_history_response import KeywordResearchHistoryResponse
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
    api_instance = flowhunt.AmICitedKeywordResearchApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # List Keyword Research History
        api_response = api_instance.list_keyword_research_history(workspace_id, domain_id)
        print("The response of AmICitedKeywordResearchApi->list_keyword_research_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordResearchApi->list_keyword_research_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**KeywordResearchHistoryResponse**](KeywordResearchHistoryResponse.md)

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

# **search_keywords**
> KeywordResearchResultResponse search_keywords(keyword_research_search_request)

Search Keywords

Return related keywords with volume, difficulty, CPC and bids.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_research_result_response import KeywordResearchResultResponse
from flowhunt.models.keyword_research_search_request import KeywordResearchSearchRequest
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
    api_instance = flowhunt.AmICitedKeywordResearchApi(api_client)
    keyword_research_search_request = flowhunt.KeywordResearchSearchRequest() # KeywordResearchSearchRequest | 

    try:
        # Search Keywords
        api_response = api_instance.search_keywords(keyword_research_search_request)
        print("The response of AmICitedKeywordResearchApi->search_keywords:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordResearchApi->search_keywords: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword_research_search_request** | [**KeywordResearchSearchRequest**](KeywordResearchSearchRequest.md)|  | 

### Return type

[**KeywordResearchResultResponse**](KeywordResearchResultResponse.md)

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

# **suggest_seed_keywords**
> KeywordSeedSuggestions suggest_seed_keywords(keyword_seed_suggestions_request)

Suggest Seed Keywords

Return up to 20 AI-suggested seed keywords for a topic.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_seed_suggestions import KeywordSeedSuggestions
from flowhunt.models.keyword_seed_suggestions_request import KeywordSeedSuggestionsRequest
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
    api_instance = flowhunt.AmICitedKeywordResearchApi(api_client)
    keyword_seed_suggestions_request = flowhunt.KeywordSeedSuggestionsRequest() # KeywordSeedSuggestionsRequest | 

    try:
        # Suggest Seed Keywords
        api_response = api_instance.suggest_seed_keywords(keyword_seed_suggestions_request)
        print("The response of AmICitedKeywordResearchApi->suggest_seed_keywords:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordResearchApi->suggest_seed_keywords: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword_seed_suggestions_request** | [**KeywordSeedSuggestionsRequest**](KeywordSeedSuggestionsRequest.md)|  | 

### Return type

[**KeywordSeedSuggestions**](KeywordSeedSuggestions.md)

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

