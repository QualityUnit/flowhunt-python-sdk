# flowhunt.AmICitedPromptsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**analyze_amicited_prompt_coverage_owner**](AmICitedPromptsApi.md#analyze_amicited_prompt_coverage_owner) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/analyze-owner | Analyze Amicited Prompt Coverage Owner
[**clear_amicited_prompt_coverage_owner**](AmICitedPromptsApi.md#clear_amicited_prompt_coverage_owner) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Clear Amicited Prompt Coverage Owner
[**create_amicited_prompt**](AmICitedPromptsApi.md#create_amicited_prompt) | **POST** /v2/amicited/prompts/ | Create Amicited Prompt
[**create_amicited_prompts_bulk**](AmICitedPromptsApi.md#create_amicited_prompts_bulk) | **POST** /v2/amicited/prompts/bulk | Create Amicited Prompts Bulk
[**delete_amicited_prompt**](AmICitedPromptsApi.md#delete_amicited_prompt) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Delete Amicited Prompt
[**delete_amicited_prompts_bulk**](AmICitedPromptsApi.md#delete_amicited_prompts_bulk) | **POST** /v2/amicited/prompts/bulk-delete | Delete Amicited Prompts Bulk
[**export_amicited_prompt**](AmICitedPromptsApi.md#export_amicited_prompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/export | Export Amicited Prompt
[**generate_amicited_prompt_fanout**](AmICitedPromptsApi.md#generate_amicited_prompt_fanout) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/generate | Generate Amicited Prompt Fanout
[**generate_amicited_prompts_from_url**](AmICitedPromptsApi.md#generate_amicited_prompts_from_url) | **POST** /v2/amicited/prompts/generate-from-url | Generate Amicited Prompts From Url
[**get_amicited_prompt**](AmICitedPromptsApi.md#get_amicited_prompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Get Amicited Prompt
[**get_amicited_prompt_coverage**](AmICitedPromptsApi.md#get_amicited_prompt_coverage) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage | Get Amicited Prompt Coverage
[**get_amicited_prompt_fanout**](AmICitedPromptsApi.md#get_amicited_prompt_fanout) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out | Get Amicited Prompt Fanout
[**get_amicited_prompt_fanout_history**](AmICitedPromptsApi.md#get_amicited_prompt_fanout_history) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/history | Get Amicited Prompt Fanout History
[**get_amicited_prompt_monitoring_forecast**](AmICitedPromptsApi.md#get_amicited_prompt_monitoring_forecast) | **GET** /v2/amicited/prompts/monitoring/forecast | Get Amicited Prompt Monitoring Forecast
[**get_amicited_prompts_csv_export_status**](AmICitedPromptsApi.md#get_amicited_prompts_csv_export_status) | **GET** /v2/amicited/prompts/export-csv/{task_id} | Get Amicited Prompts Csv Export Status
[**list_amicited_prompt_articles**](AmICitedPromptsApi.md#list_amicited_prompt_articles) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/articles | List Amicited Prompt Articles
[**list_amicited_prompt_fanout_suggestions**](AmICitedPromptsApi.md#list_amicited_prompt_fanout_suggestions) | **GET** /v2/amicited/domains/{domain_id}/prompts/fan-out-suggestions | List Amicited Prompt Fanout Suggestions
[**list_amicited_prompts**](AmICitedPromptsApi.md#list_amicited_prompts) | **GET** /v2/amicited/prompts/ | List Amicited Prompts
[**list_amicited_providers**](AmICitedPromptsApi.md#list_amicited_providers) | **GET** /v2/amicited/prompts/providers | List Amicited Providers
[**lookup_amicited_prompts**](AmICitedPromptsApi.md#lookup_amicited_prompts) | **POST** /v2/amicited/prompts/bulk-lookup | Lookup Amicited Prompts
[**preview_amicited_prompt_monitoring_change**](AmICitedPromptsApi.md#preview_amicited_prompt_monitoring_change) | **POST** /v2/amicited/prompts/monitoring/forecast | Preview Amicited Prompt Monitoring Change
[**recompute_amicited_prompt_coverage**](AmICitedPromptsApi.md#recompute_amicited_prompt_coverage) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/recompute | Recompute Amicited Prompt Coverage
[**reprocess_amicited_prompt**](AmICitedPromptsApi.md#reprocess_amicited_prompt) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/reprocess | Reprocess Amicited Prompt
[**reprocess_amicited_prompts_bulk**](AmICitedPromptsApi.md#reprocess_amicited_prompts_bulk) | **POST** /v2/amicited/prompts/bulk-reprocess | Reprocess Amicited Prompts Bulk
[**set_amicited_prompt_coverage_owner**](AmICitedPromptsApi.md#set_amicited_prompt_coverage_owner) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Set Amicited Prompt Coverage Owner
[**set_amicited_prompts_country_bulk**](AmICitedPromptsApi.md#set_amicited_prompts_country_bulk) | **POST** /v2/amicited/prompts/bulk-country | Set Amicited Prompts Country Bulk
[**set_amicited_prompts_providers_bulk**](AmICitedPromptsApi.md#set_amicited_prompts_providers_bulk) | **POST** /v2/amicited/prompts/bulk-providers | Set Amicited Prompts Providers Bulk
[**set_amicited_prompts_schedule_bulk**](AmICitedPromptsApi.md#set_amicited_prompts_schedule_bulk) | **POST** /v2/amicited/prompts/bulk-schedule | Set Amicited Prompts Schedule Bulk
[**set_amicited_prompts_tag_bulk**](AmICitedPromptsApi.md#set_amicited_prompts_tag_bulk) | **POST** /v2/amicited/prompts/bulk-tag | Set Amicited Prompts Tag Bulk
[**start_amicited_prompts_csv_export**](AmICitedPromptsApi.md#start_amicited_prompts_csv_export) | **POST** /v2/amicited/prompts/export-csv | Start Amicited Prompts Csv Export
[**update_amicited_prompt**](AmICitedPromptsApi.md#update_amicited_prompt) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Update Amicited Prompt


# **analyze_amicited_prompt_coverage_owner**
> PromptCoverageAnalyzeOwnerResponse analyze_amicited_prompt_coverage_owner(prompt_id, domain_id, workspace_id, prompt_coverage_owner_request)

Analyze Amicited Prompt Coverage Owner

Analyze, pin, and score one selected same-domain owner candidate.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_coverage_analyze_owner_response import PromptCoverageAnalyzeOwnerResponse
from flowhunt.models.prompt_coverage_owner_request import PromptCoverageOwnerRequest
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    prompt_coverage_owner_request = flowhunt.PromptCoverageOwnerRequest() # PromptCoverageOwnerRequest | 

    try:
        # Analyze Amicited Prompt Coverage Owner
        api_response = api_instance.analyze_amicited_prompt_coverage_owner(prompt_id, domain_id, workspace_id, prompt_coverage_owner_request)
        print("The response of AmICitedPromptsApi->analyze_amicited_prompt_coverage_owner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->analyze_amicited_prompt_coverage_owner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **prompt_coverage_owner_request** | [**PromptCoverageOwnerRequest**](PromptCoverageOwnerRequest.md)|  | 

### Return type

[**PromptCoverageAnalyzeOwnerResponse**](PromptCoverageAnalyzeOwnerResponse.md)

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

# **clear_amicited_prompt_coverage_owner**
> PromptOwnerResponse clear_amicited_prompt_coverage_owner(prompt_id, domain_id, workspace_id)

Clear Amicited Prompt Coverage Owner

Clear the pinned owner so the next recompute proposes one again.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_owner_response import PromptOwnerResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Clear Amicited Prompt Coverage Owner
        api_response = api_instance.clear_amicited_prompt_coverage_owner(prompt_id, domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->clear_amicited_prompt_coverage_owner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->clear_amicited_prompt_coverage_owner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**PromptOwnerResponse**](PromptOwnerResponse.md)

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

# **create_amicited_prompt**
> AmICitedPromptResponse create_amicited_prompt(workspace_id, am_i_cited_prompt_create_request)

Create Amicited Prompt

Create an AmICited prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_create_request import AmICitedPromptCreateRequest
from flowhunt.models.am_i_cited_prompt_response import AmICitedPromptResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_create_request = flowhunt.AmICitedPromptCreateRequest() # AmICitedPromptCreateRequest | 

    try:
        # Create Amicited Prompt
        api_response = api_instance.create_amicited_prompt(workspace_id, am_i_cited_prompt_create_request)
        print("The response of AmICitedPromptsApi->create_amicited_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->create_amicited_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_create_request** | [**AmICitedPromptCreateRequest**](AmICitedPromptCreateRequest.md)|  | 

### Return type

[**AmICitedPromptResponse**](AmICitedPromptResponse.md)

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

# **create_amicited_prompts_bulk**
> List[AmICitedPromptResponse] create_amicited_prompts_bulk(workspace_id, am_i_cited_prompt_bulk_create_request)

Create Amicited Prompts Bulk

Bulk-create AmICited prompts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_create_request import AmICitedPromptBulkCreateRequest
from flowhunt.models.am_i_cited_prompt_response import AmICitedPromptResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_create_request = flowhunt.AmICitedPromptBulkCreateRequest() # AmICitedPromptBulkCreateRequest | 

    try:
        # Create Amicited Prompts Bulk
        api_response = api_instance.create_amicited_prompts_bulk(workspace_id, am_i_cited_prompt_bulk_create_request)
        print("The response of AmICitedPromptsApi->create_amicited_prompts_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->create_amicited_prompts_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_create_request** | [**AmICitedPromptBulkCreateRequest**](AmICitedPromptBulkCreateRequest.md)|  | 

### Return type

[**List[AmICitedPromptResponse]**](AmICitedPromptResponse.md)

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

# **delete_amicited_prompt**
> Completed delete_amicited_prompt(prompt_id, domain_id, workspace_id)

Delete Amicited Prompt

Delete an AmICited prompt.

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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Amicited Prompt
        api_response = api_instance.delete_amicited_prompt(prompt_id, domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->delete_amicited_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->delete_amicited_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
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

# **delete_amicited_prompts_bulk**
> AmICitedPromptBulkResultResponse delete_amicited_prompts_bulk(workspace_id, am_i_cited_prompt_bulk_delete_request)

Delete Amicited Prompts Bulk

Delete many AmICited prompts at once (POST so the id list travels in the
body). Returns the number of prompts actually removed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_delete_request import AmICitedPromptBulkDeleteRequest
from flowhunt.models.am_i_cited_prompt_bulk_result_response import AmICitedPromptBulkResultResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_delete_request = flowhunt.AmICitedPromptBulkDeleteRequest() # AmICitedPromptBulkDeleteRequest | 

    try:
        # Delete Amicited Prompts Bulk
        api_response = api_instance.delete_amicited_prompts_bulk(workspace_id, am_i_cited_prompt_bulk_delete_request)
        print("The response of AmICitedPromptsApi->delete_amicited_prompts_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->delete_amicited_prompts_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_delete_request** | [**AmICitedPromptBulkDeleteRequest**](AmICitedPromptBulkDeleteRequest.md)|  | 

### Return type

[**AmICitedPromptBulkResultResponse**](AmICitedPromptBulkResultResponse.md)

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

# **export_amicited_prompt**
> AmICitedPromptExportResponse export_amicited_prompt(prompt_id, domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)

Export Amicited Prompt

Return the prompt's provider-response report as Markdown.

Single source of truth for the export document: the same server-side
renderer builds the report shown in the prompt-detail Export dialog and
the input document for AI Article generation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_export_response import AmICitedPromptExportResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    days = 30 # int |  (optional) (default to 30)
    start_date = '2013-10-20' # date |  (optional)
    end_date = '2013-10-20' # date |  (optional)

    try:
        # Export Amicited Prompt
        api_response = api_instance.export_amicited_prompt(prompt_id, domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedPromptsApi->export_amicited_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->export_amicited_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **days** | **int**|  | [optional] [default to 30]
 **start_date** | **date**|  | [optional] 
 **end_date** | **date**|  | [optional] 

### Return type

[**AmICitedPromptExportResponse**](AmICitedPromptExportResponse.md)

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

# **generate_amicited_prompt_fanout**
> AmICitedFanOutGenerateResponse generate_amicited_prompt_fanout(prompt_id, domain_id, workspace_id, am_i_cited_fan_out_generate_request)

Generate Amicited Prompt Fanout

Enqueue async (re)generation of the prompt's fan-out queries.

Returns 202 immediately; generation runs in a singleton Celery task so the
request never blocks on the LLM flow. ``regenerate=true`` drops the existing
fan-out and rebuilds it; the default is a no-op when fan-out already exists.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fan_out_generate_request import AmICitedFanOutGenerateRequest
from flowhunt.models.am_i_cited_fan_out_generate_response import AmICitedFanOutGenerateResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_fan_out_generate_request = flowhunt.AmICitedFanOutGenerateRequest() # AmICitedFanOutGenerateRequest | 

    try:
        # Generate Amicited Prompt Fanout
        api_response = api_instance.generate_amicited_prompt_fanout(prompt_id, domain_id, workspace_id, am_i_cited_fan_out_generate_request)
        print("The response of AmICitedPromptsApi->generate_amicited_prompt_fanout:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->generate_amicited_prompt_fanout: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **am_i_cited_fan_out_generate_request** | [**AmICitedFanOutGenerateRequest**](AmICitedFanOutGenerateRequest.md)|  | 

### Return type

[**AmICitedFanOutGenerateResponse**](AmICitedFanOutGenerateResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generate_amicited_prompts_from_url**
> AmICitedPromptSuggestionsResponse generate_amicited_prompts_from_url(workspace_id, am_i_cited_prompt_generate_request)

Generate Amicited Prompts From Url

Generate prompt suggestions from a page's HTML (not persisted).

On any fetch/model failure we return 502 so the client can fall back to
manual prompt entry.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_generate_request import AmICitedPromptGenerateRequest
from flowhunt.models.am_i_cited_prompt_suggestions_response import AmICitedPromptSuggestionsResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_generate_request = flowhunt.AmICitedPromptGenerateRequest() # AmICitedPromptGenerateRequest | 

    try:
        # Generate Amicited Prompts From Url
        api_response = api_instance.generate_amicited_prompts_from_url(workspace_id, am_i_cited_prompt_generate_request)
        print("The response of AmICitedPromptsApi->generate_amicited_prompts_from_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->generate_amicited_prompts_from_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_generate_request** | [**AmICitedPromptGenerateRequest**](AmICitedPromptGenerateRequest.md)|  | 

### Return type

[**AmICitedPromptSuggestionsResponse**](AmICitedPromptSuggestionsResponse.md)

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

# **get_amicited_prompt**
> AmICitedPromptResponse get_amicited_prompt(prompt_id, domain_id, workspace_id)

Get Amicited Prompt

Get a single AmICited prompt by ID.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_response import AmICitedPromptResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Amicited Prompt
        api_response = api_instance.get_amicited_prompt(prompt_id, domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->get_amicited_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->get_amicited_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedPromptResponse**](AmICitedPromptResponse.md)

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

# **get_amicited_prompt_coverage**
> PromptCoverageResponse get_amicited_prompt_coverage(prompt_id, domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)

Get Amicited Prompt Coverage

Return the prompt's owning page and per-sub-question coverage (#7665).

Reads stored semantic coverage plus cached organic query/page metrics; it
never embeds and never charges. ``is_stale`` tells the client whether the
semantic verdict predates the prompt, fan-out, or scoring revision.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_coverage_response import PromptCoverageResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    days = 90 # int | Trailing window length for organic owner evidence; ignored when start_date is provided (optional) (default to 90)
    start_date = '2013-10-20' # date | First UTC day for organic owner evidence; requires end_date and overrides days (optional)
    end_date = '2013-10-20' # date | Last UTC day for organic owner evidence; requires start_date (optional)

    try:
        # Get Amicited Prompt Coverage
        api_response = api_instance.get_amicited_prompt_coverage(prompt_id, domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedPromptsApi->get_amicited_prompt_coverage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->get_amicited_prompt_coverage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **days** | **int**| Trailing window length for organic owner evidence; ignored when start_date is provided | [optional] [default to 90]
 **start_date** | **date**| First UTC day for organic owner evidence; requires end_date and overrides days | [optional] 
 **end_date** | **date**| Last UTC day for organic owner evidence; requires start_date | [optional] 

### Return type

[**PromptCoverageResponse**](PromptCoverageResponse.md)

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

# **get_amicited_prompt_fanout**
> AmICitedFanOutResponse get_amicited_prompt_fanout(prompt_id, domain_id, workspace_id)

Get Amicited Prompt Fanout

Return the prompt's fan-out queries and last-generated timestamp.

``generated_at`` is null and ``queries`` empty until the fan-out has been
generated (manually or after the prompt's providers finish).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fan_out_response import AmICitedFanOutResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Amicited Prompt Fanout
        api_response = api_instance.get_amicited_prompt_fanout(prompt_id, domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->get_amicited_prompt_fanout:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->get_amicited_prompt_fanout: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedFanOutResponse**](AmICitedFanOutResponse.md)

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

# **get_amicited_prompt_fanout_history**
> AmICitedFanOutHistoryResponse get_amicited_prompt_fanout_history(prompt_id, domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)

Get Amicited Prompt Fanout History

Return how the prompt's fan-out queries moved over the selected window.

Built from the append-only fan-out records written on every scrape, so it
shows sub-queries the engines have started or stopped running — which the
current-set endpoint above cannot. ``queries`` is empty (not an error) for a
prompt no LLM-Scraper engine has scraped in the window.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fan_out_history_response import AmICitedFanOutHistoryResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    days = 30 # int | Window length in days; ignored when start_date and end_date are given (optional) (default to 30)
    start_date = '2013-10-20' # date | First day (UTC) of a custom range; needs end_date (optional)
    end_date = '2013-10-20' # date | Last day (UTC) of a custom range of at most 3660 days; overrides days (optional)

    try:
        # Get Amicited Prompt Fanout History
        api_response = api_instance.get_amicited_prompt_fanout_history(prompt_id, domain_id, workspace_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedPromptsApi->get_amicited_prompt_fanout_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->get_amicited_prompt_fanout_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **days** | **int**| Window length in days; ignored when start_date and end_date are given | [optional] [default to 30]
 **start_date** | **date**| First day (UTC) of a custom range; needs end_date | [optional] 
 **end_date** | **date**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] 

### Return type

[**AmICitedFanOutHistoryResponse**](AmICitedFanOutHistoryResponse.md)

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

# **get_amicited_prompt_monitoring_forecast**
> AmICitedMonitoringForecastResponse get_amicited_prompt_monitoring_forecast(workspace_id, domain_id=domain_id, limit=limit, offset=offset, sort=sort, order=order)

Get Amicited Prompt Monitoring Forecast

Forecast prompt response usage from the real scheduler cadence.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_monitoring_forecast_response import AmICitedMonitoringForecastResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str |  (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)
    sort = 'estimated_monthly_responses' # str |  (optional) (default to 'estimated_monthly_responses')
    order = 'desc' # str |  (optional) (default to 'desc')

    try:
        # Get Amicited Prompt Monitoring Forecast
        api_response = api_instance.get_amicited_prompt_monitoring_forecast(workspace_id, domain_id=domain_id, limit=limit, offset=offset, sort=sort, order=order)
        print("The response of AmICitedPromptsApi->get_amicited_prompt_monitoring_forecast:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->get_amicited_prompt_monitoring_forecast: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]
 **sort** | **str**|  | [optional] [default to &#39;estimated_monthly_responses&#39;]
 **order** | **str**|  | [optional] [default to &#39;desc&#39;]

### Return type

[**AmICitedMonitoringForecastResponse**](AmICitedMonitoringForecastResponse.md)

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

# **get_amicited_prompts_csv_export_status**
> TaskResponse get_amicited_prompts_csv_export_status(task_id, workspace_id, domain_id)

Get Amicited Prompts Csv Export Status

Poll a prompt CSV export task; returns the download URL once ready.

``domain_id`` scopes the S3-key tenant check so a leaked task id cannot be
polled against a different domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.task_response import TaskResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    task_id = 'task_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain ID

    try:
        # Get Amicited Prompts Csv Export Status
        api_response = api_instance.get_amicited_prompts_csv_export_status(task_id, workspace_id, domain_id)
        print("The response of AmICitedPromptsApi->get_amicited_prompts_csv_export_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->get_amicited_prompts_csv_export_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **task_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain ID | 

### Return type

[**TaskResponse**](TaskResponse.md)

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

# **list_amicited_prompt_articles**
> AmICitedPromptArticlesResponse list_amicited_prompt_articles(prompt_id, domain_id, workspace_id)

List Amicited Prompt Articles

Return the articles generated from a tracked prompt (issue #6738).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_articles_response import AmICitedPromptArticlesResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Prompt Articles
        api_response = api_instance.list_amicited_prompt_articles(prompt_id, domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->list_amicited_prompt_articles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->list_amicited_prompt_articles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedPromptArticlesResponse**](AmICitedPromptArticlesResponse.md)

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

# **list_amicited_prompt_fanout_suggestions**
> AmICitedPromptFanOutSuggestionsResponse list_amicited_prompt_fanout_suggestions(domain_id, workspace_id)

List Amicited Prompt Fanout Suggestions

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_fan_out_suggestions_response import AmICitedPromptFanOutSuggestionsResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Prompt Fanout Suggestions
        api_response = api_instance.list_amicited_prompt_fanout_suggestions(domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->list_amicited_prompt_fanout_suggestions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->list_amicited_prompt_fanout_suggestions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedPromptFanOutSuggestionsResponse**](AmICitedPromptFanOutSuggestionsResponse.md)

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

# **list_amicited_prompts**
> AmICitedPromptListResponse list_amicited_prompts(workspace_id, domain_id, tag_id=tag_id, search=search, collector=collector, limit=limit, offset=offset)

List Amicited Prompts

List the workspace's AmICited prompts for a domain.

Pass ``search`` to filter by a case-insensitive substring of the prompt
text — used by the article generator's prompt picker over large prompt
sets.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_list_response import AmICitedPromptListResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain ID
    tag_id = 'tag_id_example' # str | Optional tag filter (optional)
    search = 'search_example' # str | Case-insensitive substring match on prompt text (optional)
    collector = 'collector_example' # str | Only prompts AmICited Desktop checks ('desktop') or the cloud checks ('cloud'). Omit for both. On prompts-metrics it narrows the rows, not the header stats. (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Amicited Prompts
        api_response = api_instance.list_amicited_prompts(workspace_id, domain_id, tag_id=tag_id, search=search, collector=collector, limit=limit, offset=offset)
        print("The response of AmICitedPromptsApi->list_amicited_prompts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->list_amicited_prompts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain ID | 
 **tag_id** | **str**| Optional tag filter | [optional] 
 **search** | **str**| Case-insensitive substring match on prompt text | [optional] 
 **collector** | **str**| Only prompts AmICited Desktop checks (&#39;desktop&#39;) or the cloud checks (&#39;cloud&#39;). Omit for both. On prompts-metrics it narrows the rows, not the header stats. | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**AmICitedPromptListResponse**](AmICitedPromptListResponse.md)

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

# **list_amicited_providers**
> AmICitedProviderListResponse list_amicited_providers(workspace_id)

List Amicited Providers

Return the scraper-provider registry (slug + enabled flag).

Single source of truth for the "providers" multi-select in the Add / Edit
prompt dialogs and the bulk-edit action; served straight from
``scraper_methods.yaml`` so shipping a new provider auto-appears in the UI.
``workspace_id`` is on the path for auth-context symmetry; the registry
itself is workspace-independent.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_provider_list_response import AmICitedProviderListResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Providers
        api_response = api_instance.list_amicited_providers(workspace_id)
        print("The response of AmICitedPromptsApi->list_amicited_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->list_amicited_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedProviderListResponse**](AmICitedProviderListResponse.md)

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

# **lookup_amicited_prompts**
> AmICitedPromptListResponse lookup_amicited_prompts(workspace_id, am_i_cited_prompt_bulk_lookup_request)

Lookup Amicited Prompts

Return which of the posted texts the domain already tracks as prompts.

A read, POSTed so the text list travels in the body like the other bulk
endpoints. The reports that offer "Track" on their rows ask this instead of
paging the prompt list, which only ever sees the newest page and so offers
to track prompts the workspace already runs (issue #8732).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_lookup_request import AmICitedPromptBulkLookupRequest
from flowhunt.models.am_i_cited_prompt_list_response import AmICitedPromptListResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_lookup_request = flowhunt.AmICitedPromptBulkLookupRequest() # AmICitedPromptBulkLookupRequest | 

    try:
        # Lookup Amicited Prompts
        api_response = api_instance.lookup_amicited_prompts(workspace_id, am_i_cited_prompt_bulk_lookup_request)
        print("The response of AmICitedPromptsApi->lookup_amicited_prompts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->lookup_amicited_prompts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_lookup_request** | [**AmICitedPromptBulkLookupRequest**](AmICitedPromptBulkLookupRequest.md)|  | 

### Return type

[**AmICitedPromptListResponse**](AmICitedPromptListResponse.md)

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

# **preview_amicited_prompt_monitoring_change**
> AmICitedMonitoringPreviewResponse preview_amicited_prompt_monitoring_change(am_i_cited_monitoring_preview_request)

Preview Amicited Prompt Monitoring Change

Preview a monitoring change without saving or reserving quota.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_monitoring_preview_request import AmICitedMonitoringPreviewRequest
from flowhunt.models.am_i_cited_monitoring_preview_response import AmICitedMonitoringPreviewResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    am_i_cited_monitoring_preview_request = flowhunt.AmICitedMonitoringPreviewRequest() # AmICitedMonitoringPreviewRequest | 

    try:
        # Preview Amicited Prompt Monitoring Change
        api_response = api_instance.preview_amicited_prompt_monitoring_change(am_i_cited_monitoring_preview_request)
        print("The response of AmICitedPromptsApi->preview_amicited_prompt_monitoring_change:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->preview_amicited_prompt_monitoring_change: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **am_i_cited_monitoring_preview_request** | [**AmICitedMonitoringPreviewRequest**](AmICitedMonitoringPreviewRequest.md)|  | 

### Return type

[**AmICitedMonitoringPreviewResponse**](AmICitedMonitoringPreviewResponse.md)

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

# **recompute_amicited_prompt_coverage**
> PromptCoverageRecomputeResponse recompute_amicited_prompt_coverage(prompt_id, domain_id, workspace_id, force=force)

Recompute Amicited Prompt Coverage

Re-score one prompt's ownership and fan-out coverage.

Scoped to a single prompt, and a no-op (``status="skipped"``, no credits)
when the prompt, its fan-out, the candidate pages' vectors, and the scoring
revision are all unchanged since the last run.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_coverage_recompute_response import PromptCoverageRecomputeResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    force = False # bool | Re-score even when every input is already current (optional) (default to False)

    try:
        # Recompute Amicited Prompt Coverage
        api_response = api_instance.recompute_amicited_prompt_coverage(prompt_id, domain_id, workspace_id, force=force)
        print("The response of AmICitedPromptsApi->recompute_amicited_prompt_coverage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->recompute_amicited_prompt_coverage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **force** | **bool**| Re-score even when every input is already current | [optional] [default to False]

### Return type

[**PromptCoverageRecomputeResponse**](PromptCoverageRecomputeResponse.md)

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

# **reprocess_amicited_prompt**
> AmICitedPromptReprocessResponse reprocess_amicited_prompt(prompt_id, domain_id, workspace_id)

Reprocess Amicited Prompt

Trigger an on-demand full reprocess of the prompt.

Runs the same pipeline the periodic scheduler runs for a due prompt:
re-scrape every provider, after which the settle-windowed beats derive
fan-out and rebuild the semantic map. Returns 202 immediately. A request
while a run is already in flight is a no-op (``status="already_processing"``)
so repeated clicks never enqueue duplicate work.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_reprocess_response import AmICitedPromptReprocessResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Reprocess Amicited Prompt
        api_response = api_instance.reprocess_amicited_prompt(prompt_id, domain_id, workspace_id)
        print("The response of AmICitedPromptsApi->reprocess_amicited_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->reprocess_amicited_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedPromptReprocessResponse**](AmICitedPromptReprocessResponse.md)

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

# **reprocess_amicited_prompts_bulk**
> AmICitedPromptBulkReprocessResponse reprocess_amicited_prompts_bulk(workspace_id, am_i_cited_prompt_bulk_reprocess_request)

Reprocess Amicited Prompts Bulk

Trigger an on-demand full reprocess of many AmICited prompts at once.

Runs the same pipeline as the single-prompt ``/{prompt_id}/reprocess`` for
every selected prompt. Returns 202 immediately with how many runs were
enqueued and how many prompts were skipped because a run was already in
flight (or the id is not in this workspace + domain).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_reprocess_request import AmICitedPromptBulkReprocessRequest
from flowhunt.models.am_i_cited_prompt_bulk_reprocess_response import AmICitedPromptBulkReprocessResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_reprocess_request = flowhunt.AmICitedPromptBulkReprocessRequest() # AmICitedPromptBulkReprocessRequest | 

    try:
        # Reprocess Amicited Prompts Bulk
        api_response = api_instance.reprocess_amicited_prompts_bulk(workspace_id, am_i_cited_prompt_bulk_reprocess_request)
        print("The response of AmICitedPromptsApi->reprocess_amicited_prompts_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->reprocess_amicited_prompts_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_reprocess_request** | [**AmICitedPromptBulkReprocessRequest**](AmICitedPromptBulkReprocessRequest.md)|  | 

### Return type

[**AmICitedPromptBulkReprocessResponse**](AmICitedPromptBulkReprocessResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_amicited_prompt_coverage_owner**
> PromptOwnerResponse set_amicited_prompt_coverage_owner(prompt_id, domain_id, workspace_id, prompt_coverage_owner_request)

Set Amicited Prompt Coverage Owner

Analyze and pin the page that owns this prompt, then recompute coverage.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_coverage_owner_request import PromptCoverageOwnerRequest
from flowhunt.models.prompt_owner_response import PromptOwnerResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    prompt_coverage_owner_request = flowhunt.PromptCoverageOwnerRequest() # PromptCoverageOwnerRequest | 

    try:
        # Set Amicited Prompt Coverage Owner
        api_response = api_instance.set_amicited_prompt_coverage_owner(prompt_id, domain_id, workspace_id, prompt_coverage_owner_request)
        print("The response of AmICitedPromptsApi->set_amicited_prompt_coverage_owner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->set_amicited_prompt_coverage_owner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **prompt_coverage_owner_request** | [**PromptCoverageOwnerRequest**](PromptCoverageOwnerRequest.md)|  | 

### Return type

[**PromptOwnerResponse**](PromptOwnerResponse.md)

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

# **set_amicited_prompts_country_bulk**
> AmICitedPromptBulkCountryResponse set_amicited_prompts_country_bulk(workspace_id, am_i_cited_prompt_bulk_country_request)

Set Amicited Prompts Country Bulk

Move many AmICited prompts to another tracking country. Prompts that
already exist in that country are left in place and returned as skipped.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_country_request import AmICitedPromptBulkCountryRequest
from flowhunt.models.am_i_cited_prompt_bulk_country_response import AmICitedPromptBulkCountryResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_country_request = flowhunt.AmICitedPromptBulkCountryRequest() # AmICitedPromptBulkCountryRequest | 

    try:
        # Set Amicited Prompts Country Bulk
        api_response = api_instance.set_amicited_prompts_country_bulk(workspace_id, am_i_cited_prompt_bulk_country_request)
        print("The response of AmICitedPromptsApi->set_amicited_prompts_country_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->set_amicited_prompts_country_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_country_request** | [**AmICitedPromptBulkCountryRequest**](AmICitedPromptBulkCountryRequest.md)|  | 

### Return type

[**AmICitedPromptBulkCountryResponse**](AmICitedPromptBulkCountryResponse.md)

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

# **set_amicited_prompts_providers_bulk**
> AmICitedPromptBulkResultResponse set_amicited_prompts_providers_bulk(workspace_id, am_i_cited_prompt_bulk_providers_request)

Set Amicited Prompts Providers Bulk

Set the scraper-provider allow-list on many AmICited prompts at once.

``providers=null`` clears the list (falls back to "all currently enabled
providers"); an empty list is rejected. Returns the number of
prompts actually updated.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_providers_request import AmICitedPromptBulkProvidersRequest
from flowhunt.models.am_i_cited_prompt_bulk_result_response import AmICitedPromptBulkResultResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_providers_request = flowhunt.AmICitedPromptBulkProvidersRequest() # AmICitedPromptBulkProvidersRequest | 

    try:
        # Set Amicited Prompts Providers Bulk
        api_response = api_instance.set_amicited_prompts_providers_bulk(workspace_id, am_i_cited_prompt_bulk_providers_request)
        print("The response of AmICitedPromptsApi->set_amicited_prompts_providers_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->set_amicited_prompts_providers_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_providers_request** | [**AmICitedPromptBulkProvidersRequest**](AmICitedPromptBulkProvidersRequest.md)|  | 

### Return type

[**AmICitedPromptBulkResultResponse**](AmICitedPromptBulkResultResponse.md)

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

# **set_amicited_prompts_schedule_bulk**
> AmICitedPromptBulkResultResponse set_amicited_prompts_schedule_bulk(workspace_id, am_i_cited_prompt_bulk_schedule_request)

Set Amicited Prompts Schedule Bulk

Set the scan schedule (how often the prompt is re-scanned) on many
AmICited prompts at once. Returns the number of prompts actually updated.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_result_response import AmICitedPromptBulkResultResponse
from flowhunt.models.am_i_cited_prompt_bulk_schedule_request import AmICitedPromptBulkScheduleRequest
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_schedule_request = flowhunt.AmICitedPromptBulkScheduleRequest() # AmICitedPromptBulkScheduleRequest | 

    try:
        # Set Amicited Prompts Schedule Bulk
        api_response = api_instance.set_amicited_prompts_schedule_bulk(workspace_id, am_i_cited_prompt_bulk_schedule_request)
        print("The response of AmICitedPromptsApi->set_amicited_prompts_schedule_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->set_amicited_prompts_schedule_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_schedule_request** | [**AmICitedPromptBulkScheduleRequest**](AmICitedPromptBulkScheduleRequest.md)|  | 

### Return type

[**AmICitedPromptBulkResultResponse**](AmICitedPromptBulkResultResponse.md)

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

# **set_amicited_prompts_tag_bulk**
> AmICitedPromptBulkResultResponse set_amicited_prompts_tag_bulk(workspace_id, am_i_cited_prompt_bulk_tag_request)

Set Amicited Prompts Tag Bulk

Assign (or clear, with ``tag_id=null``) a tag on many AmICited prompts at
once. Returns the number of prompts actually updated.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_bulk_result_response import AmICitedPromptBulkResultResponse
from flowhunt.models.am_i_cited_prompt_bulk_tag_request import AmICitedPromptBulkTagRequest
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_bulk_tag_request = flowhunt.AmICitedPromptBulkTagRequest() # AmICitedPromptBulkTagRequest | 

    try:
        # Set Amicited Prompts Tag Bulk
        api_response = api_instance.set_amicited_prompts_tag_bulk(workspace_id, am_i_cited_prompt_bulk_tag_request)
        print("The response of AmICitedPromptsApi->set_amicited_prompts_tag_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->set_amicited_prompts_tag_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_bulk_tag_request** | [**AmICitedPromptBulkTagRequest**](AmICitedPromptBulkTagRequest.md)|  | 

### Return type

[**AmICitedPromptBulkResultResponse**](AmICitedPromptBulkResultResponse.md)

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

# **start_amicited_prompts_csv_export**
> TaskResponse start_amicited_prompts_csv_export(workspace_id, am_i_cited_prompt_export_csv_request)

Start Amicited Prompts Csv Export

Start an async CSV export of the domain's tracked prompts.

Returns a task id the client polls at ``GET /export-csv/{task_id}``. The
export streams only Postgres data (prompt fields + tag names) so it scales to
large domains without expensive Elasticsearch reads. Optional
``tag_id``/``country``/``search`` filters mirror the dashboard view.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_export_csv_request import AmICitedPromptExportCsvRequest
from flowhunt.models.task_response import TaskResponse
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_export_csv_request = flowhunt.AmICitedPromptExportCsvRequest() # AmICitedPromptExportCsvRequest | 

    try:
        # Start Amicited Prompts Csv Export
        api_response = api_instance.start_amicited_prompts_csv_export(workspace_id, am_i_cited_prompt_export_csv_request)
        print("The response of AmICitedPromptsApi->start_amicited_prompts_csv_export:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->start_amicited_prompts_csv_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_export_csv_request** | [**AmICitedPromptExportCsvRequest**](AmICitedPromptExportCsvRequest.md)|  | 

### Return type

[**TaskResponse**](TaskResponse.md)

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

# **update_amicited_prompt**
> AmICitedPromptResponse update_amicited_prompt(prompt_id, domain_id, workspace_id, am_i_cited_prompt_update_request)

Update Amicited Prompt

Update an AmICited prompt.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_prompt_response import AmICitedPromptResponse
from flowhunt.models.am_i_cited_prompt_update_request import AmICitedPromptUpdateRequest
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
    api_instance = flowhunt.AmICitedPromptsApi(api_client)
    prompt_id = 'prompt_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_prompt_update_request = flowhunt.AmICitedPromptUpdateRequest() # AmICitedPromptUpdateRequest | 

    try:
        # Update Amicited Prompt
        api_response = api_instance.update_amicited_prompt(prompt_id, domain_id, workspace_id, am_i_cited_prompt_update_request)
        print("The response of AmICitedPromptsApi->update_amicited_prompt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPromptsApi->update_amicited_prompt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **am_i_cited_prompt_update_request** | [**AmICitedPromptUpdateRequest**](AmICitedPromptUpdateRequest.md)|  | 

### Return type

[**AmICitedPromptResponse**](AmICitedPromptResponse.md)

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

