# flowhunt.AmICitedMarketingMixApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_job**](AmICitedMarketingMixApi.md#cancel_job) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id}/cancel | Cancel Job
[**create_model**](AmICitedMarketingMixApi.md#create_model) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models | Create Model
[**delete_model**](AmICitedMarketingMixApi.md#delete_model) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Delete Model
[**delete_version**](AmICitedMarketingMixApi.md#delete_version) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Delete Version
[**get_campaign_group_suggestion**](AmICitedMarketingMixApi.md#get_campaign_group_suggestion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions/{task_id} | Get Campaign Group Suggestion
[**get_job**](AmICitedMarketingMixApi.md#get_job) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id} | Get Job
[**get_model**](AmICitedMarketingMixApi.md#get_model) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Get Model
[**get_status**](AmICitedMarketingMixApi.md#get_status) | **GET** /v2/amicited/marketing-mix | Get Status
[**get_version**](AmICitedMarketingMixApi.md#get_version) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Get Version
[**list_campaigns**](AmICitedMarketingMixApi.md#list_campaigns) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaigns | List Campaigns
[**list_ga4_events**](AmICitedMarketingMixApi.md#list_ga4_events) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/ga4-events | List Ga4 Events
[**list_jobs**](AmICitedMarketingMixApi.md#list_jobs) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs | List Jobs
[**list_models**](AmICitedMarketingMixApi.md#list_models) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models | List Models
[**list_scenarios**](AmICitedMarketingMixApi.md#list_scenarios) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | List Scenarios
[**list_versions**](AmICitedMarketingMixApi.md#list_versions) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions | List Versions
[**readiness**](AmICitedMarketingMixApi.md#readiness) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/readiness | Readiness
[**scenario**](AmICitedMarketingMixApi.md#scenario) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | Scenario
[**source_metadata**](AmICitedMarketingMixApi.md#source_metadata) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/source-metadata | Source Metadata
[**start_campaign_group_suggestion**](AmICitedMarketingMixApi.md#start_campaign_group_suggestion) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions | Start Campaign Group Suggestion
[**train**](AmICitedMarketingMixApi.md#train) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/train | Train
[**update_model**](AmICitedMarketingMixApi.md#update_model) | **PATCH** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Update Model


# **cancel_job**
> MmmJobResponse cancel_job(domain_id, model_id, job_id, workspace_id)

Cancel Job

Cancel job.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_job_response import MmmJobResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    job_id = 'job_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Cancel Job
        api_response = api_instance.cancel_job(domain_id, model_id, job_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->cancel_job:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->cancel_job: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **job_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmJobResponse**](MmmJobResponse.md)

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

# **create_model**
> MmmModelSummaryResponse create_model(domain_id, workspace_id, mmm_model_create_request)

Create Model

Create model.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_model_create_request import MmmModelCreateRequest
from flowhunt.models.mmm_model_summary_response import MmmModelSummaryResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    mmm_model_create_request = flowhunt.MmmModelCreateRequest() # MmmModelCreateRequest | 

    try:
        # Create Model
        api_response = api_instance.create_model(domain_id, workspace_id, mmm_model_create_request)
        print("The response of AmICitedMarketingMixApi->create_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->create_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **mmm_model_create_request** | [**MmmModelCreateRequest**](MmmModelCreateRequest.md)|  | 

### Return type

[**MmmModelSummaryResponse**](MmmModelSummaryResponse.md)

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

# **delete_model**
> Completed delete_model(domain_id, model_id, workspace_id)

Delete Model

Delete model.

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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Model
        api_response = api_instance.delete_model(domain_id, model_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->delete_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->delete_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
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

# **delete_version**
> Completed delete_version(domain_id, model_id, version_id, workspace_id)

Delete Version

Delete version.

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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    version_id = 'version_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Version
        api_response = api_instance.delete_version(domain_id, model_id, version_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->delete_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->delete_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **version_id** | **str**|  | 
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

# **get_campaign_group_suggestion**
> MmmCampaignGroupSuggestionResponse get_campaign_group_suggestion(domain_id, task_id, workspace_id)

Get Campaign Group Suggestion

Return a campaign-group suggestion's state and, once done, its groups.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_campaign_group_suggestion_response import MmmCampaignGroupSuggestionResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    task_id = 'task_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Campaign Group Suggestion
        api_response = api_instance.get_campaign_group_suggestion(domain_id, task_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->get_campaign_group_suggestion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->get_campaign_group_suggestion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **task_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmCampaignGroupSuggestionResponse**](MmmCampaignGroupSuggestionResponse.md)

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

# **get_job**
> MmmJobResponse get_job(domain_id, model_id, job_id, workspace_id)

Get Job

Return job.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_job_response import MmmJobResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    job_id = 'job_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Job
        api_response = api_instance.get_job(domain_id, model_id, job_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->get_job:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->get_job: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **job_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmJobResponse**](MmmJobResponse.md)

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

# **get_model**
> MmmModelResponse get_model(domain_id, model_id, workspace_id)

Get Model

Return model.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_model_response import MmmModelResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Model
        api_response = api_instance.get_model(domain_id, model_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->get_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->get_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmModelResponse**](MmmModelResponse.md)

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

# **get_status**
> MmmWorkspaceStatusResponse get_status(workspace_id)

Get Status

Return status.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_workspace_status_response import MmmWorkspaceStatusResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Status
        api_response = api_instance.get_status(workspace_id)
        print("The response of AmICitedMarketingMixApi->get_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->get_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**MmmWorkspaceStatusResponse**](MmmWorkspaceStatusResponse.md)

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

# **get_version**
> MmmModelVersionResponse get_version(domain_id, model_id, version_id, workspace_id)

Get Version

Return version.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_model_version_response import MmmModelVersionResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    version_id = 'version_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Version
        api_response = api_instance.get_version(domain_id, model_id, version_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->get_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->get_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **version_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmModelVersionResponse**](MmmModelVersionResponse.md)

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

# **list_campaigns**
> MmmCampaignListResponse list_campaigns(domain_id, workspace_id, start, end, platform)

List Campaigns

Return the domain's ad campaigns in a window, to split a platform by.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_campaign_list_response import MmmCampaignListResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    start = '2013-10-20' # date | 
    end = '2013-10-20' # date | 
    platform = ['platform_example'] # List[str] | 

    try:
        # List Campaigns
        api_response = api_instance.list_campaigns(domain_id, workspace_id, start, end, platform)
        print("The response of AmICitedMarketingMixApi->list_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->list_campaigns: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **start** | **date**|  | 
 **end** | **date**|  | 
 **platform** | [**List[str]**](str.md)|  | 

### Return type

[**MmmCampaignListResponse**](MmmCampaignListResponse.md)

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

# **list_ga4_events**
> MmmGa4EventListResponse list_ga4_events(domain_id, workspace_id, start, end)

List Ga4 Events

Return the GA4 event names a domain recorded, to pick an event goal.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_ga4_event_list_response import MmmGa4EventListResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    start = '2013-10-20' # date | 
    end = '2013-10-20' # date | 

    try:
        # List Ga4 Events
        api_response = api_instance.list_ga4_events(domain_id, workspace_id, start, end)
        print("The response of AmICitedMarketingMixApi->list_ga4_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->list_ga4_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **start** | **date**|  | 
 **end** | **date**|  | 

### Return type

[**MmmGa4EventListResponse**](MmmGa4EventListResponse.md)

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

# **list_jobs**
> MmmJobListResponse list_jobs(domain_id, model_id, workspace_id, limit=limit)

List Jobs

Return jobs.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_job_list_response import MmmJobListResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List Jobs
        api_response = api_instance.list_jobs(domain_id, model_id, workspace_id, limit=limit)
        print("The response of AmICitedMarketingMixApi->list_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->list_jobs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**MmmJobListResponse**](MmmJobListResponse.md)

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

# **list_models**
> MmmModelListResponse list_models(domain_id, workspace_id)

List Models

Return models.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_model_list_response import MmmModelListResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Models
        api_response = api_instance.list_models(domain_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->list_models:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->list_models: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmModelListResponse**](MmmModelListResponse.md)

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

# **list_scenarios**
> MmmScenarioListResponse list_scenarios(domain_id, model_id, workspace_id)

List Scenarios

Return scenarios.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_scenario_list_response import MmmScenarioListResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Scenarios
        api_response = api_instance.list_scenarios(domain_id, model_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->list_scenarios:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->list_scenarios: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmScenarioListResponse**](MmmScenarioListResponse.md)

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

# **list_versions**
> MmmModelVersionListResponse list_versions(domain_id, model_id, workspace_id)

List Versions

Return versions.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_model_version_list_response import MmmModelVersionListResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Versions
        api_response = api_instance.list_versions(domain_id, model_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->list_versions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->list_versions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmModelVersionListResponse**](MmmModelVersionListResponse.md)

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

# **readiness**
> MmmReadinessResponse readiness(domain_id, model_id, workspace_id)

Readiness

Check this operation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_readiness_response import MmmReadinessResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Readiness
        api_response = api_instance.readiness(domain_id, model_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->readiness:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->readiness: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmReadinessResponse**](MmmReadinessResponse.md)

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

# **scenario**
> MmmJobResponse scenario(domain_id, model_id, workspace_id, mmm_scenario_start_request)

Scenario

Handle scenario.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_job_response import MmmJobResponse
from flowhunt.models.mmm_scenario_start_request import MmmScenarioStartRequest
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    mmm_scenario_start_request = flowhunt.MmmScenarioStartRequest() # MmmScenarioStartRequest | 

    try:
        # Scenario
        api_response = api_instance.scenario(domain_id, model_id, workspace_id, mmm_scenario_start_request)
        print("The response of AmICitedMarketingMixApi->scenario:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->scenario: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **mmm_scenario_start_request** | [**MmmScenarioStartRequest**](MmmScenarioStartRequest.md)|  | 

### Return type

[**MmmJobResponse**](MmmJobResponse.md)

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

# **source_metadata**
> MmmSourceMetadataResponse source_metadata(domain_id, workspace_id)

Source Metadata

Return metadata.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_source_metadata_response import MmmSourceMetadataResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Source Metadata
        api_response = api_instance.source_metadata(domain_id, workspace_id)
        print("The response of AmICitedMarketingMixApi->source_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->source_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**MmmSourceMetadataResponse**](MmmSourceMetadataResponse.md)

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

# **start_campaign_group_suggestion**
> MmmCampaignGroupSuggestionResponse start_campaign_group_suggestion(domain_id, workspace_id, mmm_campaign_group_suggestion_request)

Start Campaign Group Suggestion

Start an AI suggestion of campaign groups; poll it by its id.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_campaign_group_suggestion_request import MmmCampaignGroupSuggestionRequest
from flowhunt.models.mmm_campaign_group_suggestion_response import MmmCampaignGroupSuggestionResponse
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    mmm_campaign_group_suggestion_request = flowhunt.MmmCampaignGroupSuggestionRequest() # MmmCampaignGroupSuggestionRequest | 

    try:
        # Start Campaign Group Suggestion
        api_response = api_instance.start_campaign_group_suggestion(domain_id, workspace_id, mmm_campaign_group_suggestion_request)
        print("The response of AmICitedMarketingMixApi->start_campaign_group_suggestion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->start_campaign_group_suggestion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **mmm_campaign_group_suggestion_request** | [**MmmCampaignGroupSuggestionRequest**](MmmCampaignGroupSuggestionRequest.md)|  | 

### Return type

[**MmmCampaignGroupSuggestionResponse**](MmmCampaignGroupSuggestionResponse.md)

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

# **train**
> MmmJobResponse train(domain_id, model_id, workspace_id, mmm_job_start_request)

Train

Handle train.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_job_response import MmmJobResponse
from flowhunt.models.mmm_job_start_request import MmmJobStartRequest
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    mmm_job_start_request = flowhunt.MmmJobStartRequest() # MmmJobStartRequest | 

    try:
        # Train
        api_response = api_instance.train(domain_id, model_id, workspace_id, mmm_job_start_request)
        print("The response of AmICitedMarketingMixApi->train:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->train: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **mmm_job_start_request** | [**MmmJobStartRequest**](MmmJobStartRequest.md)|  | 

### Return type

[**MmmJobResponse**](MmmJobResponse.md)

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

# **update_model**
> MmmModelSummaryResponse update_model(domain_id, model_id, workspace_id, mmm_model_update_request)

Update Model

Update model.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.mmm_model_summary_response import MmmModelSummaryResponse
from flowhunt.models.mmm_model_update_request import MmmModelUpdateRequest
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
    api_instance = flowhunt.AmICitedMarketingMixApi(api_client)
    domain_id = 'domain_id_example' # str | 
    model_id = 'model_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    mmm_model_update_request = flowhunt.MmmModelUpdateRequest() # MmmModelUpdateRequest | 

    try:
        # Update Model
        api_response = api_instance.update_model(domain_id, model_id, workspace_id, mmm_model_update_request)
        print("The response of AmICitedMarketingMixApi->update_model:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedMarketingMixApi->update_model: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **model_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **mmm_model_update_request** | [**MmmModelUpdateRequest**](MmmModelUpdateRequest.md)|  | 

### Return type

[**MmmModelSummaryResponse**](MmmModelSummaryResponse.md)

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

