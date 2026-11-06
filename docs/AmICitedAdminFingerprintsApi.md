# flowhunt.AmICitedAdminFingerprintsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_fingerprint**](AmICitedAdminFingerprintsApi.md#create_fingerprint) | **POST** /v2/amicited/admin/fingerprints | Create Fingerprint
[**delete_fingerprint**](AmICitedAdminFingerprintsApi.md#delete_fingerprint) | **DELETE** /v2/amicited/admin/fingerprints/{fingerprint_id} | Delete Fingerprint
[**get_health_summary**](AmICitedAdminFingerprintsApi.md#get_health_summary) | **GET** /v2/amicited/admin/fingerprints/health | Get Health Summary
[**list_fingerprints**](AmICitedAdminFingerprintsApi.md#list_fingerprints) | **GET** /v2/amicited/admin/fingerprints | List Fingerprints
[**reactivate_fingerprint**](AmICitedAdminFingerprintsApi.md#reactivate_fingerprint) | **POST** /v2/amicited/admin/fingerprints/{fingerprint_id}/reactivate | Reactivate Fingerprint


# **create_fingerprint**
> AmICitedFingerprintResponse create_fingerprint(workspace_id, am_i_cited_fingerprint_create_request)

Create Fingerprint

Manually add a new fingerprint.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fingerprint_create_request import AmICitedFingerprintCreateRequest
from flowhunt.models.am_i_cited_fingerprint_response import AmICitedFingerprintResponse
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
    api_instance = flowhunt.AmICitedAdminFingerprintsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_fingerprint_create_request = flowhunt.AmICitedFingerprintCreateRequest() # AmICitedFingerprintCreateRequest | 

    try:
        # Create Fingerprint
        api_response = api_instance.create_fingerprint(workspace_id, am_i_cited_fingerprint_create_request)
        print("The response of AmICitedAdminFingerprintsApi->create_fingerprint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAdminFingerprintsApi->create_fingerprint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_fingerprint_create_request** | [**AmICitedFingerprintCreateRequest**](AmICitedFingerprintCreateRequest.md)|  | 

### Return type

[**AmICitedFingerprintResponse**](AmICitedFingerprintResponse.md)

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

# **delete_fingerprint**
> delete_fingerprint(fingerprint_id, workspace_id)

Delete Fingerprint

Remove a fingerprint.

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
    api_instance = flowhunt.AmICitedAdminFingerprintsApi(api_client)
    fingerprint_id = 'fingerprint_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Fingerprint
        api_instance.delete_fingerprint(fingerprint_id, workspace_id)
    except Exception as e:
        print("Exception when calling AmICitedAdminFingerprintsApi->delete_fingerprint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fingerprint_id** | **str**|  | 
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

# **get_health_summary**
> AmICitedFingerprintHealthSummaryResponse get_health_summary(workspace_id, provider=provider)

Get Health Summary

Return summary dashboard stats for fingerprints.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fingerprint_health_summary_response import AmICitedFingerprintHealthSummaryResponse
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
    api_instance = flowhunt.AmICitedAdminFingerprintsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    provider = 'provider_example' # str | Filter by provider (optional)

    try:
        # Get Health Summary
        api_response = api_instance.get_health_summary(workspace_id, provider=provider)
        print("The response of AmICitedAdminFingerprintsApi->get_health_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAdminFingerprintsApi->get_health_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **provider** | **str**| Filter by provider | [optional] 

### Return type

[**AmICitedFingerprintHealthSummaryResponse**](AmICitedFingerprintHealthSummaryResponse.md)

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

# **list_fingerprints**
> AmICitedFingerprintListResponse list_fingerprints(workspace_id, provider=provider)

List Fingerprints

List all fingerprints with their health metrics.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fingerprint_list_response import AmICitedFingerprintListResponse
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
    api_instance = flowhunt.AmICitedAdminFingerprintsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    provider = 'provider_example' # str | Filter by provider (optional)

    try:
        # List Fingerprints
        api_response = api_instance.list_fingerprints(workspace_id, provider=provider)
        print("The response of AmICitedAdminFingerprintsApi->list_fingerprints:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAdminFingerprintsApi->list_fingerprints: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **provider** | **str**| Filter by provider | [optional] 

### Return type

[**AmICitedFingerprintListResponse**](AmICitedFingerprintListResponse.md)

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

# **reactivate_fingerprint**
> AmICitedFingerprintResponse reactivate_fingerprint(fingerprint_id, workspace_id)

Reactivate Fingerprint

Manually reactivate an expired fingerprint.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_fingerprint_response import AmICitedFingerprintResponse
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
    api_instance = flowhunt.AmICitedAdminFingerprintsApi(api_client)
    fingerprint_id = 'fingerprint_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Reactivate Fingerprint
        api_response = api_instance.reactivate_fingerprint(fingerprint_id, workspace_id)
        print("The response of AmICitedAdminFingerprintsApi->reactivate_fingerprint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAdminFingerprintsApi->reactivate_fingerprint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fingerprint_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AmICitedFingerprintResponse**](AmICitedFingerprintResponse.md)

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

