# flowhunt.AmICitedPlatformConnectionsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_import**](AmICitedPlatformConnectionsApi.md#confirm_import) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import | Confirm Import
[**create_import_quote**](AmICitedPlatformConnectionsApi.md#create_import_quote) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-quote | Create Import Quote
[**delete_domain_platform_connection**](AmICitedPlatformConnectionsApi.md#delete_domain_platform_connection) | **DELETE** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Delete Domain Platform Connection
[**get_domain_platform_connection**](AmICitedPlatformConnectionsApi.md#get_domain_platform_connection) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Get Domain Platform Connection
[**list_available_platform_resources**](AmICitedPlatformConnectionsApi.md#list_available_platform_resources) | **GET** /v2/amicited/platform-connections/resources/{platform} | List Available Platform Resources
[**list_domain_platform_connections**](AmICitedPlatformConnectionsApi.md#list_domain_platform_connections) | **GET** /v2/amicited/platform-connections/domains/{domain_id} | List Domain Platform Connections
[**list_import_options**](AmICitedPlatformConnectionsApi.md#list_import_options) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-options | List Import Options
[**list_meta_campaigns**](AmICitedPlatformConnectionsApi.md#list_meta_campaigns) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns | List Meta Campaigns
[**list_platform_sync_statuses**](AmICitedPlatformConnectionsApi.md#list_platform_sync_statuses) | **GET** /v2/amicited/platform-connections/sync-status | List Platform Sync Statuses
[**preview_meta_campaigns**](AmICitedPlatformConnectionsApi.md#preview_meta_campaigns) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns/preview | Preview Meta Campaigns
[**reimport_history**](AmICitedPlatformConnectionsApi.md#reimport_history) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/reimport-history | Reimport History
[**retry_import**](AmICitedPlatformConnectionsApi.md#retry_import) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/retry-import | Retry Import
[**set_meta_campaign_scope**](AmICitedPlatformConnectionsApi.md#set_meta_campaign_scope) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaign-scope | Set Meta Campaign Scope
[**upsert_domain_platform_connection**](AmICitedPlatformConnectionsApi.md#upsert_domain_platform_connection) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Upsert Domain Platform Connection


# **confirm_import**
> AmICitedImportQuoteResponse confirm_import(domain_id, platform, workspace_id, am_i_cited_import_confirm_request)

Confirm Import

Accept a quote and start the historical import it priced.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_import_confirm_request import AmICitedImportConfirmRequest
from flowhunt.models.am_i_cited_import_quote_response import AmICitedImportQuoteResponse
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_import_confirm_request = flowhunt.AmICitedImportConfirmRequest() # AmICitedImportConfirmRequest | 

    try:
        # Confirm Import
        api_response = api_instance.confirm_import(domain_id, platform, workspace_id, am_i_cited_import_confirm_request)
        print("The response of AmICitedPlatformConnectionsApi->confirm_import:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->confirm_import: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_import_confirm_request** | [**AmICitedImportConfirmRequest**](AmICitedImportConfirmRequest.md)|  | 

### Return type

[**AmICitedImportQuoteResponse**](AmICitedImportQuoteResponse.md)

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

# **create_import_quote**
> AmICitedImportQuoteResponse create_import_quote(domain_id, platform, workspace_id, am_i_cited_import_quote_request)

Create Import Quote

Price the historical import a proposed mapping would run.

Takes the property the caller is about to map rather than reading a saved
one: saving the mapping is what commits the workspace to daily storage
charges, so the price comes first. Creating a mapping no longer starts an
import on its own -- this quote, and the confirmation below, release it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_import_quote_request import AmICitedImportQuoteRequest
from flowhunt.models.am_i_cited_import_quote_response import AmICitedImportQuoteResponse
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_import_quote_request = flowhunt.AmICitedImportQuoteRequest() # AmICitedImportQuoteRequest | 

    try:
        # Create Import Quote
        api_response = api_instance.create_import_quote(domain_id, platform, workspace_id, am_i_cited_import_quote_request)
        print("The response of AmICitedPlatformConnectionsApi->create_import_quote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->create_import_quote: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_import_quote_request** | [**AmICitedImportQuoteRequest**](AmICitedImportQuoteRequest.md)|  | 

### Return type

[**AmICitedImportQuoteResponse**](AmICitedImportQuoteResponse.md)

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

# **delete_domain_platform_connection**
> delete_domain_platform_connection(domain_id, platform, workspace_id)

Delete Domain Platform Connection

Remove one domain platform mapping.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Domain Platform Connection
        api_instance.delete_domain_platform_connection(domain_id, platform, workspace_id)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->delete_domain_platform_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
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

# **get_domain_platform_connection**
> AmICitedPlatformConnectionResponse get_domain_platform_connection(domain_id, platform, workspace_id)

Get Domain Platform Connection

Get one domain platform mapping, or null when it is unmapped.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_connection_response import AmICitedPlatformConnectionResponse
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Domain Platform Connection
        api_response = api_instance.get_domain_platform_connection(domain_id, platform, workspace_id)
        print("The response of AmICitedPlatformConnectionsApi->get_domain_platform_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->get_domain_platform_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedPlatformConnectionResponse**](AmICitedPlatformConnectionResponse.md)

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

# **list_available_platform_resources**
> AmICitedAvailablePlatformResourcesResponse list_available_platform_resources(platform, workspace_id)

List Available Platform Resources

List live resources selectable for a platform.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_available_platform_resources_response import AmICitedAvailablePlatformResourcesResponse
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Available Platform Resources
        api_response = api_instance.list_available_platform_resources(platform, workspace_id)
        print("The response of AmICitedPlatformConnectionsApi->list_available_platform_resources:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->list_available_platform_resources: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedAvailablePlatformResourcesResponse**](AmICitedAvailablePlatformResourcesResponse.md)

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

# **list_domain_platform_connections**
> AmICitedPlatformConnectionsResponse list_domain_platform_connections(domain_id, workspace_id)

List Domain Platform Connections

List every platform mapping for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_connections_response import AmICitedPlatformConnectionsResponse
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Domain Platform Connections
        api_response = api_instance.list_domain_platform_connections(domain_id, workspace_id)
        print("The response of AmICitedPlatformConnectionsApi->list_domain_platform_connections:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->list_domain_platform_connections: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedPlatformConnectionsResponse**](AmICitedPlatformConnectionsResponse.md)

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

# **list_import_options**
> AmICitedImportOptionsResponse list_import_options(domain_id, platform, workspace_id, am_i_cited_import_options_request)

List Import Options

Price every offered backfill window for a property being considered.

One provider measurement prices every option, so the picker shows real
prices rather than making the user quote each window to compare them.
Nothing is persisted here: only the window chosen becomes a quote.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_import_options_request import AmICitedImportOptionsRequest
from flowhunt.models.am_i_cited_import_options_response import AmICitedImportOptionsResponse
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_import_options_request = flowhunt.AmICitedImportOptionsRequest() # AmICitedImportOptionsRequest | 

    try:
        # List Import Options
        api_response = api_instance.list_import_options(domain_id, platform, workspace_id, am_i_cited_import_options_request)
        print("The response of AmICitedPlatformConnectionsApi->list_import_options:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->list_import_options: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_import_options_request** | [**AmICitedImportOptionsRequest**](AmICitedImportOptionsRequest.md)|  | 

### Return type

[**AmICitedImportOptionsResponse**](AmICitedImportOptionsResponse.md)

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

# **list_meta_campaigns**
> AmICitedMetaCampaignAssignmentsResponse list_meta_campaigns(domain_id, workspace_id)

List Meta Campaigns

List the mapped Meta accounts' campaigns and which domain imports each.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_meta_campaign_assignments_response import AmICitedMetaCampaignAssignmentsResponse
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Meta Campaigns
        api_response = api_instance.list_meta_campaigns(domain_id, workspace_id)
        print("The response of AmICitedPlatformConnectionsApi->list_meta_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->list_meta_campaigns: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedMetaCampaignAssignmentsResponse**](AmICitedMetaCampaignAssignmentsResponse.md)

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

# **list_platform_sync_statuses**
> AmICitedSyncReadinessResponse list_platform_sync_statuses(workspace_id, domain_id, mart_tables=mart_tables, start_date=start_date, end_date=end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)

List Platform Sync Statuses

Report import status and pending marts for requested report windows.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_sync_readiness_response import AmICitedSyncReadinessResponse
from flowhunt.models.mart_table import MartTable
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    mart_tables = [flowhunt.MartTable()] # List[MartTable] |  (optional)
    start_date = '2013-10-20' # date |  (optional)
    end_date = '2013-10-20' # date |  (optional)
    comparison_start_date = '2013-10-20' # date |  (optional)
    comparison_end_date = '2013-10-20' # date |  (optional)

    try:
        # List Platform Sync Statuses
        api_response = api_instance.list_platform_sync_statuses(workspace_id, domain_id, mart_tables=mart_tables, start_date=start_date, end_date=end_date, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date)
        print("The response of AmICitedPlatformConnectionsApi->list_platform_sync_statuses:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->list_platform_sync_statuses: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **mart_tables** | [**List[MartTable]**](MartTable.md)|  | [optional] 
 **start_date** | **date**|  | [optional] 
 **end_date** | **date**|  | [optional] 
 **comparison_start_date** | **date**|  | [optional] 
 **comparison_end_date** | **date**|  | [optional] 

### Return type

[**AmICitedSyncReadinessResponse**](AmICitedSyncReadinessResponse.md)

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

# **preview_meta_campaigns**
> AmICitedMetaCampaignAssignmentsResponse preview_meta_campaigns(domain_id, workspace_id, am_i_cited_meta_campaign_scope_request)

Preview Meta Campaigns

Show how a proposed scope would assign the campaigns, without saving it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_meta_campaign_assignments_response import AmICitedMetaCampaignAssignmentsResponse
from flowhunt.models.am_i_cited_meta_campaign_scope_request import AmICitedMetaCampaignScopeRequest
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_meta_campaign_scope_request = flowhunt.AmICitedMetaCampaignScopeRequest() # AmICitedMetaCampaignScopeRequest | 

    try:
        # Preview Meta Campaigns
        api_response = api_instance.preview_meta_campaigns(domain_id, workspace_id, am_i_cited_meta_campaign_scope_request)
        print("The response of AmICitedPlatformConnectionsApi->preview_meta_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->preview_meta_campaigns: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_meta_campaign_scope_request** | [**AmICitedMetaCampaignScopeRequest**](AmICitedMetaCampaignScopeRequest.md)|  | 

### Return type

[**AmICitedMetaCampaignAssignmentsResponse**](AmICitedMetaCampaignAssignmentsResponse.md)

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

# **reimport_history**
> reimport_history(domain_id, platform, workspace_id)

Reimport History

Re-import a paid platform's whole history now, free of a quote.

For a source that reads healthy while holding gaps. Answers 409 for a
platform without a history re-import and while an import is running.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Reimport History
        api_instance.reimport_history(domain_id, platform, workspace_id)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->reimport_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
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

# **retry_import**
> retry_import(domain_id, platform, workspace_id)

Retry Import

Re-run the daily import now, free of a quote.

Only an import that failed or stopped partway can be retried; anything else
answers 409.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Retry Import
        api_instance.retry_import(domain_id, platform, workspace_id)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->retry_import: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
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

# **set_meta_campaign_scope**
> AmICitedMetaCampaignAssignmentsResponse set_meta_campaign_scope(domain_id, workspace_id, am_i_cited_meta_campaign_scope_request)

Set Meta Campaign Scope

Save the scope and re-import the domain's Meta history under it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_meta_campaign_assignments_response import AmICitedMetaCampaignAssignmentsResponse
from flowhunt.models.am_i_cited_meta_campaign_scope_request import AmICitedMetaCampaignScopeRequest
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_meta_campaign_scope_request = flowhunt.AmICitedMetaCampaignScopeRequest() # AmICitedMetaCampaignScopeRequest | 

    try:
        # Set Meta Campaign Scope
        api_response = api_instance.set_meta_campaign_scope(domain_id, workspace_id, am_i_cited_meta_campaign_scope_request)
        print("The response of AmICitedPlatformConnectionsApi->set_meta_campaign_scope:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->set_meta_campaign_scope: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_meta_campaign_scope_request** | [**AmICitedMetaCampaignScopeRequest**](AmICitedMetaCampaignScopeRequest.md)|  | 

### Return type

[**AmICitedMetaCampaignAssignmentsResponse**](AmICitedMetaCampaignAssignmentsResponse.md)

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

# **upsert_domain_platform_connection**
> AmICitedPlatformConnectionResponse upsert_domain_platform_connection(domain_id, platform, workspace_id, am_i_cited_platform_connection_upsert_request)

Upsert Domain Platform Connection

Create or replace one domain platform mapping.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_platform_connection_response import AmICitedPlatformConnectionResponse
from flowhunt.models.am_i_cited_platform_connection_upsert_request import AmICitedPlatformConnectionUpsertRequest
from flowhunt.models.am_i_cited_platform_path import AmICitedPlatformPath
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
    api_instance = flowhunt.AmICitedPlatformConnectionsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    platform = flowhunt.AmICitedPlatformPath() # AmICitedPlatformPath | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_platform_connection_upsert_request = flowhunt.AmICitedPlatformConnectionUpsertRequest() # AmICitedPlatformConnectionUpsertRequest | 

    try:
        # Upsert Domain Platform Connection
        api_response = api_instance.upsert_domain_platform_connection(domain_id, platform, workspace_id, am_i_cited_platform_connection_upsert_request)
        print("The response of AmICitedPlatformConnectionsApi->upsert_domain_platform_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPlatformConnectionsApi->upsert_domain_platform_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **platform** | [**AmICitedPlatformPath**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_platform_connection_upsert_request** | [**AmICitedPlatformConnectionUpsertRequest**](AmICitedPlatformConnectionUpsertRequest.md)|  | 

### Return type

[**AmICitedPlatformConnectionResponse**](AmICitedPlatformConnectionResponse.md)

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

