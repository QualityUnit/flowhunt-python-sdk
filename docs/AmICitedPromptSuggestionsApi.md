# flowhunt.AmICitedPromptSuggestionsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_amicited_prompt_suggestion**](AmICitedPromptSuggestionsApi.md#delete_amicited_prompt_suggestion) | **DELETE** /v2/amicited/domains/{domain_id}/prompt-suggestions/{suggestion_id} | Delete Amicited Prompt Suggestion
[**list_amicited_prompt_suggestions**](AmICitedPromptSuggestionsApi.md#list_amicited_prompt_suggestions) | **GET** /v2/amicited/prompt-suggestions | List Amicited Prompt Suggestions
[**record_amicited_prompt_suggestion**](AmICitedPromptSuggestionsApi.md#record_amicited_prompt_suggestion) | **POST** /v2/amicited/prompt-suggestions/record | Record Amicited Prompt Suggestion


# **delete_amicited_prompt_suggestion**
> Completed delete_amicited_prompt_suggestion(suggestion_id, domain_id, workspace_id)

Delete Amicited Prompt Suggestion

Delete an AmICited prompt suggestion.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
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
    api_instance = flowhunt.AmICitedPromptSuggestionsApi(api_client)
    suggestion_id = 'suggestion_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Amicited Prompt Suggestion
        api_response = api_instance.delete_amicited_prompt_suggestion(suggestion_id, domain_id, workspace_id)
        print("The response of AmICitedPromptSuggestionsApi->delete_amicited_prompt_suggestion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptSuggestionsApi->delete_amicited_prompt_suggestion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **suggestion_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**Completed**](Completed.md)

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

# **list_amicited_prompt_suggestions**
> AmICitedPromptSuggestionListResponse list_amicited_prompt_suggestions(workspace_id, domain_id, source_type=source_type, cursor_count=cursor_count, cursor_id=cursor_id, limit=limit)

List Amicited Prompt Suggestions

List the AmICited prompt suggestions for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_suggestion_list_response import AmICitedPromptSuggestionListResponse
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
    api_instance = flowhunt.AmICitedPromptSuggestionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain to list suggestions for
    source_type = 'source_type_example' # str | Filter by source_type (e.g. people_also_ask) (optional)
    cursor_count = 56 # int | Cursor: occurrence_count of the last item on the previous page (optional)
    cursor_id = 'cursor_id_example' # str | Cursor: suggestion_id of the last item on the previous page (optional)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List Amicited Prompt Suggestions
        api_response = api_instance.list_amicited_prompt_suggestions(workspace_id, domain_id, source_type=source_type, cursor_count=cursor_count, cursor_id=cursor_id, limit=limit)
        print("The response of AmICitedPromptSuggestionsApi->list_amicited_prompt_suggestions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptSuggestionsApi->list_amicited_prompt_suggestions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain to list suggestions for | 
 **source_type** | **str**| Filter by source_type (e.g. people_also_ask) | [optional] 
 **cursor_count** | **int**| Cursor: occurrence_count of the last item on the previous page | [optional] 
 **cursor_id** | **str**| Cursor: suggestion_id of the last item on the previous page | [optional] 
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**AmICitedPromptSuggestionListResponse**](AmICitedPromptSuggestionListResponse.md)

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

# **record_amicited_prompt_suggestion**
> AmICitedPromptSuggestionResponse record_amicited_prompt_suggestion(workspace_id, domain_id, am_i_cited_prompt_suggestion_record_request)

Record Amicited Prompt Suggestion

Record an occurrence of an AmICited prompt suggestion.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_suggestion_record_request import AmICitedPromptSuggestionRecordRequest
from flowhunt.models.am_i_cited_prompt_suggestion_response import AmICitedPromptSuggestionResponse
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
    api_instance = flowhunt.AmICitedPromptSuggestionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain the suggestion belongs to
    am_i_cited_prompt_suggestion_record_request = flowhunt.AmICitedPromptSuggestionRecordRequest() # AmICitedPromptSuggestionRecordRequest | 

    try:
        # Record Amicited Prompt Suggestion
        api_response = api_instance.record_amicited_prompt_suggestion(workspace_id, domain_id, am_i_cited_prompt_suggestion_record_request)
        print("The response of AmICitedPromptSuggestionsApi->record_amicited_prompt_suggestion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptSuggestionsApi->record_amicited_prompt_suggestion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain the suggestion belongs to | 
 **am_i_cited_prompt_suggestion_record_request** | [**AmICitedPromptSuggestionRecordRequest**](AmICitedPromptSuggestionRecordRequest.md)|  | 

### Return type

[**AmICitedPromptSuggestionResponse**](AmICitedPromptSuggestionResponse.md)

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

