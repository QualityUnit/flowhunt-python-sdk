# flowhunt.AIStudioOnboardingApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**generate_aistudio_system_prompt**](AIStudioOnboardingApi.md#generate_aistudio_system_prompt) | **POST** /v2/aistudio/onboarding/generate-system-prompt | Generate Aistudio System Prompt


# **generate_aistudio_system_prompt**
> AIStudioSystemPromptResponse generate_aistudio_system_prompt(workspace_id, ai_studio_system_prompt_generate_request)

Generate Aistudio System Prompt

Write a chatbot's system prompt from the wizard's answers (not persisted).

On any fetch/model failure we return 502 so the client can fall back to a
hand-written prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.ai_studio_system_prompt_generate_request import AIStudioSystemPromptGenerateRequest
from flowhunt.models.ai_studio_system_prompt_response import AIStudioSystemPromptResponse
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
    api_instance = flowhunt.AIStudioOnboardingApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    ai_studio_system_prompt_generate_request = flowhunt.AIStudioSystemPromptGenerateRequest() # AIStudioSystemPromptGenerateRequest | 

    try:
        # Generate Aistudio System Prompt
        api_response = api_instance.generate_aistudio_system_prompt(workspace_id, ai_studio_system_prompt_generate_request)
        print("The response of AIStudioOnboardingApi->generate_aistudio_system_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIStudioOnboardingApi->generate_aistudio_system_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **ai_studio_system_prompt_generate_request** | [**AIStudioSystemPromptGenerateRequest**](AIStudioSystemPromptGenerateRequest.md)|  | 

### Return type

[**AIStudioSystemPromptResponse**](AIStudioSystemPromptResponse.md)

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

