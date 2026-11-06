# flowhunt.AmICitedDomainsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**activate_amicited_domain**](AmICitedDomainsApi.md#activate_amicited_domain) | **POST** /v2/amicited/domains/{domain_id}/activate | Activate Amicited Domain
[**create_amicited_domain**](AmICitedDomainsApi.md#create_amicited_domain) | **POST** /v2/amicited/domains | Create Amicited Domain
[**delete_amicited_domain**](AmICitedDomainsApi.md#delete_amicited_domain) | **DELETE** /v2/amicited/domains/{domain_id} | Delete Amicited Domain
[**get_active_amicited_domain**](AmICitedDomainsApi.md#get_active_amicited_domain) | **GET** /v2/amicited/domains/active | Get Active Amicited Domain
[**get_amicited_domain**](AmICitedDomainsApi.md#get_amicited_domain) | **GET** /v2/amicited/domains/{domain_id} | Get Amicited Domain
[**list_amicited_domains**](AmICitedDomainsApi.md#list_amicited_domains) | **GET** /v2/amicited/domains | List Amicited Domains
[**reactivate_amicited_domain**](AmICitedDomainsApi.md#reactivate_amicited_domain) | **POST** /v2/amicited/domains/{domain_id}/reactivate | Reactivate Amicited Domain
[**update_amicited_domain**](AmICitedDomainsApi.md#update_amicited_domain) | **PUT** /v2/amicited/domains/{domain_id} | Update Amicited Domain


# **activate_amicited_domain**
> AmICitedDomainResponse activate_amicited_domain(domain_id, workspace_id)

Activate Amicited Domain

Activate this domain and deactivate every other in the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Activate Amicited Domain
        api_response = api_instance.activate_amicited_domain(domain_id, workspace_id)
        print("The response of AmICitedDomainsApi->activate_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->activate_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedDomainResponse**](AmICitedDomainResponse.md)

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

# **create_amicited_domain**
> AmICitedDomainResponse create_amicited_domain(workspace_id, am_i_cited_domain_create_request)

Create Amicited Domain

Create a new AmICited domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_create_request import AmICitedDomainCreateRequest
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_domain_create_request = flowhunt.AmICitedDomainCreateRequest() # AmICitedDomainCreateRequest | 

    try:
        # Create Amicited Domain
        api_response = api_instance.create_amicited_domain(workspace_id, am_i_cited_domain_create_request)
        print("The response of AmICitedDomainsApi->create_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->create_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_domain_create_request** | [**AmICitedDomainCreateRequest**](AmICitedDomainCreateRequest.md)|  | 

### Return type

[**AmICitedDomainResponse**](AmICitedDomainResponse.md)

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

# **delete_amicited_domain**
> Completed delete_amicited_domain(domain_id, workspace_id)

Delete Amicited Domain

Delete an AmICited domain.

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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Amicited Domain
        api_response = api_instance.delete_amicited_domain(domain_id, workspace_id)
        print("The response of AmICitedDomainsApi->delete_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->delete_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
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

# **get_active_amicited_domain**
> AmICitedDomainResponse get_active_amicited_domain(workspace_id)

Get Active Amicited Domain

Fetch the currently-active domain in the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Active Amicited Domain
        api_response = api_instance.get_active_amicited_domain(workspace_id)
        print("The response of AmICitedDomainsApi->get_active_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->get_active_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedDomainResponse**](AmICitedDomainResponse.md)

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

# **get_amicited_domain**
> AmICitedDomainResponse get_amicited_domain(domain_id, workspace_id)

Get Amicited Domain

Fetch a single AmICited domain by its ID.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Amicited Domain
        api_response = api_instance.get_amicited_domain(domain_id, workspace_id)
        print("The response of AmICitedDomainsApi->get_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->get_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedDomainResponse**](AmICitedDomainResponse.md)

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

# **list_amicited_domains**
> List[AmICitedDomainResponse] list_amicited_domains(workspace_id)

List Amicited Domains

List every AmICited domain in the workspace.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Domains
        api_response = api_instance.list_amicited_domains(workspace_id)
        print("The response of AmICitedDomainsApi->list_amicited_domains:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->list_amicited_domains: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[AmICitedDomainResponse]**](AmICitedDomainResponse.md)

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

# **reactivate_amicited_domain**
> AmICitedDomainResponse reactivate_amicited_domain(domain_id, workspace_id)

Reactivate Amicited Domain

Clear this domain's credit block after revalidating billing.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Reactivate Amicited Domain
        api_response = api_instance.reactivate_amicited_domain(domain_id, workspace_id)
        print("The response of AmICitedDomainsApi->reactivate_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->reactivate_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedDomainResponse**](AmICitedDomainResponse.md)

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

# **update_amicited_domain**
> AmICitedDomainResponse update_amicited_domain(domain_id, workspace_id, am_i_cited_domain_update_request)

Update Amicited Domain

Update an AmICited domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse
from flowhunt.models.am_i_cited_domain_update_request import AmICitedDomainUpdateRequest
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
    api_instance = flowhunt.AmICitedDomainsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_domain_update_request = flowhunt.AmICitedDomainUpdateRequest() # AmICitedDomainUpdateRequest | 

    try:
        # Update Amicited Domain
        api_response = api_instance.update_amicited_domain(domain_id, workspace_id, am_i_cited_domain_update_request)
        print("The response of AmICitedDomainsApi->update_amicited_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDomainsApi->update_amicited_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **am_i_cited_domain_update_request** | [**AmICitedDomainUpdateRequest**](AmICitedDomainUpdateRequest.md)|  | 

### Return type

[**AmICitedDomainResponse**](AmICitedDomainResponse.md)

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

