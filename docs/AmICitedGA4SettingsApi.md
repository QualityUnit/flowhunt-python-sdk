# flowhunt.AmICitedGA4SettingsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_identity_space**](AmICitedGA4SettingsApi.md#create_identity_space) | **POST** /v2/amicited/identity-spaces | Create Identity Space
[**delete_identity_space**](AmICitedGA4SettingsApi.md#delete_identity_space) | **DELETE** /v2/amicited/identity-spaces/{space_id} | Delete Identity Space
[**get_ga4_cleansing_diagnostics**](AmICitedGA4SettingsApi.md#get_ga4_cleansing_diagnostics) | **GET** /v2/amicited/ga4-cleansing-rules/diagnostics | Get Ga4 Cleansing Diagnostics
[**get_ga4_cleansing_rules**](AmICitedGA4SettingsApi.md#get_ga4_cleansing_rules) | **GET** /v2/amicited/ga4-cleansing-rules | Get Ga4 Cleansing Rules
[**get_ga4_settings**](AmICitedGA4SettingsApi.md#get_ga4_settings) | **GET** /v2/amicited/ga4-settings | Get Ga4 Settings
[**get_identity_space**](AmICitedGA4SettingsApi.md#get_identity_space) | **GET** /v2/amicited/identity-spaces/{space_id} | Get Identity Space
[**list_identity_spaces**](AmICitedGA4SettingsApi.md#list_identity_spaces) | **GET** /v2/amicited/identity-spaces | List Identity Spaces
[**replace_ga4_cleansing_rules**](AmICitedGA4SettingsApi.md#replace_ga4_cleansing_rules) | **PUT** /v2/amicited/ga4-cleansing-rules | Replace Ga4 Cleansing Rules
[**update_ga4_settings**](AmICitedGA4SettingsApi.md#update_ga4_settings) | **PUT** /v2/amicited/ga4-settings | Update Ga4 Settings
[**update_identity_space**](AmICitedGA4SettingsApi.md#update_identity_space) | **PATCH** /v2/amicited/identity-spaces/{space_id} | Update Identity Space


# **create_identity_space**
> AmICitedIdentitySpaceResponse create_identity_space(workspace_id, am_i_cited_identity_space_upsert_request)

Create Identity Space

Create a credit- and plan-gated identity space.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_identity_space_response import AmICitedIdentitySpaceResponse
from flowhunt.models.am_i_cited_identity_space_upsert_request import AmICitedIdentitySpaceUpsertRequest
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_identity_space_upsert_request = flowhunt.AmICitedIdentitySpaceUpsertRequest() # AmICitedIdentitySpaceUpsertRequest | 

    try:
        # Create Identity Space
        api_response = api_instance.create_identity_space(workspace_id, am_i_cited_identity_space_upsert_request)
        print("The response of AmICitedGA4SettingsApi->create_identity_space:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->create_identity_space: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_identity_space_upsert_request** | [**AmICitedIdentitySpaceUpsertRequest**](AmICitedIdentitySpaceUpsertRequest.md)|  | 

### Return type

[**AmICitedIdentitySpaceResponse**](AmICitedIdentitySpaceResponse.md)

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

# **delete_identity_space**
> AmICitedIdentitySpaceGenerationResponse delete_identity_space(space_id, workspace_id)

Delete Identity Space

Delete a space without a credit gate and return the effective generation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_identity_space_generation_response import AmICitedIdentitySpaceGenerationResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    space_id = 'space_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Identity Space
        api_response = api_instance.delete_identity_space(space_id, workspace_id)
        print("The response of AmICitedGA4SettingsApi->delete_identity_space:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->delete_identity_space: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **space_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedIdentitySpaceGenerationResponse**](AmICitedIdentitySpaceGenerationResponse.md)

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

# **get_ga4_cleansing_diagnostics**
> AmICitedGA4CleansingDiagnosticsResponse get_ga4_cleansing_diagnostics(start_date, end_date, workspace_id, domain_id)

Get Ga4 Cleansing Diagnostics

Return excluded and quarantined events grouped by cleaning reason.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_cleansing_diagnostics_response import AmICitedGA4CleansingDiagnosticsResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain scope

    try:
        # Get Ga4 Cleansing Diagnostics
        api_response = api_instance.get_ga4_cleansing_diagnostics(start_date, end_date, workspace_id, domain_id)
        print("The response of AmICitedGA4SettingsApi->get_ga4_cleansing_diagnostics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->get_ga4_cleansing_diagnostics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain scope | 

### Return type

[**AmICitedGA4CleansingDiagnosticsResponse**](AmICitedGA4CleansingDiagnosticsResponse.md)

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

# **get_ga4_cleansing_rules**
> AmICitedGA4CleansingRulesResponse get_ga4_cleansing_rules(workspace_id, domain_id)

Get Ga4 Cleansing Rules

Return all seven categories and their current configuration generation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_cleansing_rules_response import AmICitedGA4CleansingRulesResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain scope

    try:
        # Get Ga4 Cleansing Rules
        api_response = api_instance.get_ga4_cleansing_rules(workspace_id, domain_id)
        print("The response of AmICitedGA4SettingsApi->get_ga4_cleansing_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->get_ga4_cleansing_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain scope | 

### Return type

[**AmICitedGA4CleansingRulesResponse**](AmICitedGA4CleansingRulesResponse.md)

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

# **get_ga4_settings**
> AmICitedGA4SettingsResponse get_ga4_settings(workspace_id, domain_id)

Get Ga4 Settings

Return retention, attribution lookback, privacy, and stored volume.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_settings_response import AmICitedGA4SettingsResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Exact domain scope

    try:
        # Get Ga4 Settings
        api_response = api_instance.get_ga4_settings(workspace_id, domain_id)
        print("The response of AmICitedGA4SettingsApi->get_ga4_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->get_ga4_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Exact domain scope | 

### Return type

[**AmICitedGA4SettingsResponse**](AmICitedGA4SettingsResponse.md)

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

# **get_identity_space**
> AmICitedIdentitySpaceResponse get_identity_space(space_id, workspace_id)

Get Identity Space

Return one identity space within the requested workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_identity_space_response import AmICitedIdentitySpaceResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    space_id = 'space_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Identity Space
        api_response = api_instance.get_identity_space(space_id, workspace_id)
        print("The response of AmICitedGA4SettingsApi->get_identity_space:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->get_identity_space: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **space_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedIdentitySpaceResponse**](AmICitedIdentitySpaceResponse.md)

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

# **list_identity_spaces**
> AmICitedIdentitySpaceListResponse list_identity_spaces(workspace_id)

List Identity Spaces

Return every declared identity space in the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_identity_space_list_response import AmICitedIdentitySpaceListResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Identity Spaces
        api_response = api_instance.list_identity_spaces(workspace_id)
        print("The response of AmICitedGA4SettingsApi->list_identity_spaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->list_identity_spaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedIdentitySpaceListResponse**](AmICitedIdentitySpaceListResponse.md)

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

# **replace_ga4_cleansing_rules**
> AmICitedGA4CleansingRulesResponse replace_ga4_cleansing_rules(workspace_id, domain_id, am_i_cited_ga4_cleansing_rules_replace_request)

Replace Ga4 Cleansing Rules

Replace and publish the domain's complete ruleset in one save.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_cleansing_rules_replace_request import AmICitedGA4CleansingRulesReplaceRequest
from flowhunt.models.am_i_cited_ga4_cleansing_rules_response import AmICitedGA4CleansingRulesResponse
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain scope
    am_i_cited_ga4_cleansing_rules_replace_request = flowhunt.AmICitedGA4CleansingRulesReplaceRequest() # AmICitedGA4CleansingRulesReplaceRequest | 

    try:
        # Replace Ga4 Cleansing Rules
        api_response = api_instance.replace_ga4_cleansing_rules(workspace_id, domain_id, am_i_cited_ga4_cleansing_rules_replace_request)
        print("The response of AmICitedGA4SettingsApi->replace_ga4_cleansing_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->replace_ga4_cleansing_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain scope | 
 **am_i_cited_ga4_cleansing_rules_replace_request** | [**AmICitedGA4CleansingRulesReplaceRequest**](AmICitedGA4CleansingRulesReplaceRequest.md)|  | 

### Return type

[**AmICitedGA4CleansingRulesResponse**](AmICitedGA4CleansingRulesResponse.md)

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

# **update_ga4_settings**
> AmICitedGA4SettingsResponse update_ga4_settings(workspace_id, domain_id, am_i_cited_ga4_settings_update_request)

Update Ga4 Settings

Set GA4 retention and the domain's attribution lookback windows.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_ga4_settings_response import AmICitedGA4SettingsResponse
from flowhunt.models.am_i_cited_ga4_settings_update_request import AmICitedGA4SettingsUpdateRequest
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Exact domain scope
    am_i_cited_ga4_settings_update_request = flowhunt.AmICitedGA4SettingsUpdateRequest() # AmICitedGA4SettingsUpdateRequest | 

    try:
        # Update Ga4 Settings
        api_response = api_instance.update_ga4_settings(workspace_id, domain_id, am_i_cited_ga4_settings_update_request)
        print("The response of AmICitedGA4SettingsApi->update_ga4_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->update_ga4_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Exact domain scope | 
 **am_i_cited_ga4_settings_update_request** | [**AmICitedGA4SettingsUpdateRequest**](AmICitedGA4SettingsUpdateRequest.md)|  | 

### Return type

[**AmICitedGA4SettingsResponse**](AmICitedGA4SettingsResponse.md)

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

# **update_identity_space**
> AmICitedIdentitySpaceResponse update_identity_space(space_id, workspace_id, am_i_cited_identity_space_upsert_request)

Update Identity Space

Replace one identity space after its update credit gate.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_identity_space_response import AmICitedIdentitySpaceResponse
from flowhunt.models.am_i_cited_identity_space_upsert_request import AmICitedIdentitySpaceUpsertRequest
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
    api_instance = flowhunt.AmICitedGA4SettingsApi(api_client)
    space_id = 'space_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_identity_space_upsert_request = flowhunt.AmICitedIdentitySpaceUpsertRequest() # AmICitedIdentitySpaceUpsertRequest | 

    try:
        # Update Identity Space
        api_response = api_instance.update_identity_space(space_id, workspace_id, am_i_cited_identity_space_upsert_request)
        print("The response of AmICitedGA4SettingsApi->update_identity_space:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedGA4SettingsApi->update_identity_space: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **space_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_identity_space_upsert_request** | [**AmICitedIdentitySpaceUpsertRequest**](AmICitedIdentitySpaceUpsertRequest.md)|  | 

### Return type

[**AmICitedIdentitySpaceResponse**](AmICitedIdentitySpaceResponse.md)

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

