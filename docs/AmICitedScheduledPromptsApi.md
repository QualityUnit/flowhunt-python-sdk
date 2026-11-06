# flowhunt.AmICitedScheduledPromptsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_scheduled_prompt**](AmICitedScheduledPromptsApi.md#create_scheduled_prompt) | **POST** /v2/amicited/scheduled-prompts | Create Scheduled Prompt
[**delete_scheduled_prompt**](AmICitedScheduledPromptsApi.md#delete_scheduled_prompt) | **DELETE** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Delete Scheduled Prompt
[**get_scheduled_prompt**](AmICitedScheduledPromptsApi.md#get_scheduled_prompt) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Get Scheduled Prompt
[**get_scheduled_prompt_calendar**](AmICitedScheduledPromptsApi.md#get_scheduled_prompt_calendar) | **GET** /v2/amicited/scheduled-prompts/calendar | Get Scheduled Prompt Calendar
[**list_scheduled_prompt_runs**](AmICitedScheduledPromptsApi.md#list_scheduled_prompt_runs) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/runs | List Scheduled Prompt Runs
[**list_scheduled_prompts**](AmICitedScheduledPromptsApi.md#list_scheduled_prompts) | **GET** /v2/amicited/scheduled-prompts | List Scheduled Prompts
[**run_scheduled_prompt_now**](AmICitedScheduledPromptsApi.md#run_scheduled_prompt_now) | **POST** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/run | Run Scheduled Prompt Now
[**update_scheduled_prompt**](AmICitedScheduledPromptsApi.md#update_scheduled_prompt) | **PATCH** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Update Scheduled Prompt


# **create_scheduled_prompt**
> ScheduledPrompt create_scheduled_prompt(workspace_id, scheduled_prompt_create_request)

Create Scheduled Prompt

Create an active scheduled prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt import ScheduledPrompt
from flowhunt.models.scheduled_prompt_create_request import ScheduledPromptCreateRequest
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    scheduled_prompt_create_request = flowhunt.ScheduledPromptCreateRequest() # ScheduledPromptCreateRequest | 

    try:
        # Create Scheduled Prompt
        api_response = api_instance.create_scheduled_prompt(workspace_id, scheduled_prompt_create_request)
        print("The response of AmICitedScheduledPromptsApi->create_scheduled_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->create_scheduled_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **scheduled_prompt_create_request** | [**ScheduledPromptCreateRequest**](ScheduledPromptCreateRequest.md)|  | 

### Return type

[**ScheduledPrompt**](ScheduledPrompt.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_scheduled_prompt**
> delete_scheduled_prompt(scheduled_prompt_id, workspace_id)

Delete Scheduled Prompt

Delete a prompt while retaining its run history.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    scheduled_prompt_id = 'scheduled_prompt_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Scheduled Prompt
        api_instance.delete_scheduled_prompt(scheduled_prompt_id, workspace_id)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->delete_scheduled_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scheduled_prompt_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_scheduled_prompt**
> ScheduledPrompt get_scheduled_prompt(scheduled_prompt_id, workspace_id)

Get Scheduled Prompt

Get one scheduled prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt import ScheduledPrompt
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    scheduled_prompt_id = 'scheduled_prompt_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Scheduled Prompt
        api_response = api_instance.get_scheduled_prompt(scheduled_prompt_id, workspace_id)
        print("The response of AmICitedScheduledPromptsApi->get_scheduled_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->get_scheduled_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scheduled_prompt_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ScheduledPrompt**](ScheduledPrompt.md)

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

# **get_scheduled_prompt_calendar**
> ScheduledPromptCalendarResponse get_scheduled_prompt_calendar(domain_id, start, end, workspace_id)

Get Scheduled Prompt Calendar

Return upcoming occurrences and recorded runs for a date range.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt_calendar_response import ScheduledPromptCalendarResponse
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    start = '2013-10-20' # date | 
    end = '2013-10-20' # date | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Scheduled Prompt Calendar
        api_response = api_instance.get_scheduled_prompt_calendar(domain_id, start, end, workspace_id)
        print("The response of AmICitedScheduledPromptsApi->get_scheduled_prompt_calendar:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->get_scheduled_prompt_calendar: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **start** | **date**|  | 
 **end** | **date**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ScheduledPromptCalendarResponse**](ScheduledPromptCalendarResponse.md)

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

# **list_scheduled_prompt_runs**
> ScheduledPromptRunListResponse list_scheduled_prompt_runs(scheduled_prompt_id, workspace_id, page=page, page_size=page_size)

List Scheduled Prompt Runs

List one scheduled prompt's runs, newest first.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt_run_list_response import ScheduledPromptRunListResponse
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    scheduled_prompt_id = 'scheduled_prompt_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    page = 1 # int |  (optional) (default to 1)
    page_size = 20 # int |  (optional) (default to 20)

    try:
        # List Scheduled Prompt Runs
        api_response = api_instance.list_scheduled_prompt_runs(scheduled_prompt_id, workspace_id, page=page, page_size=page_size)
        print("The response of AmICitedScheduledPromptsApi->list_scheduled_prompt_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->list_scheduled_prompt_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scheduled_prompt_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 20]

### Return type

[**ScheduledPromptRunListResponse**](ScheduledPromptRunListResponse.md)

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

# **list_scheduled_prompts**
> ScheduledPromptListResponse list_scheduled_prompts(domain_id, workspace_id)

List Scheduled Prompts

List scheduled prompts for one AmICited domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt_list_response import ScheduledPromptListResponse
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Scheduled Prompts
        api_response = api_instance.list_scheduled_prompts(domain_id, workspace_id)
        print("The response of AmICitedScheduledPromptsApi->list_scheduled_prompts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->list_scheduled_prompts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ScheduledPromptListResponse**](ScheduledPromptListResponse.md)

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

# **run_scheduled_prompt_now**
> ScheduledPromptRun run_scheduled_prompt_now(scheduled_prompt_id, workspace_id)

Run Scheduled Prompt Now

Queue an immediate run of an active scheduled prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt_run import ScheduledPromptRun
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    scheduled_prompt_id = 'scheduled_prompt_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Run Scheduled Prompt Now
        api_response = api_instance.run_scheduled_prompt_now(scheduled_prompt_id, workspace_id)
        print("The response of AmICitedScheduledPromptsApi->run_scheduled_prompt_now:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->run_scheduled_prompt_now: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scheduled_prompt_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ScheduledPromptRun**](ScheduledPromptRun.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_scheduled_prompt**
> ScheduledPrompt update_scheduled_prompt(scheduled_prompt_id, workspace_id, scheduled_prompt_update_request)

Update Scheduled Prompt

Edit, pause, or resume a scheduled prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.scheduled_prompt import ScheduledPrompt
from flowhunt.models.scheduled_prompt_update_request import ScheduledPromptUpdateRequest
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
    api_instance = flowhunt.AmICitedScheduledPromptsApi(api_client)
    scheduled_prompt_id = 'scheduled_prompt_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    scheduled_prompt_update_request = flowhunt.ScheduledPromptUpdateRequest() # ScheduledPromptUpdateRequest | 

    try:
        # Update Scheduled Prompt
        api_response = api_instance.update_scheduled_prompt(scheduled_prompt_id, workspace_id, scheduled_prompt_update_request)
        print("The response of AmICitedScheduledPromptsApi->update_scheduled_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedScheduledPromptsApi->update_scheduled_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scheduled_prompt_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **scheduled_prompt_update_request** | [**ScheduledPromptUpdateRequest**](ScheduledPromptUpdateRequest.md)|  | 

### Return type

[**ScheduledPrompt**](ScheduledPrompt.md)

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

