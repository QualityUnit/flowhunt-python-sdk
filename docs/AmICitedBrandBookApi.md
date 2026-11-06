# flowhunt.AmICitedBrandBookApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_brand_book_section**](AmICitedBrandBookApi.md#create_brand_book_section) | **POST** /v2/amicited/brand-book/sections | Create Brand Book Section
[**delete_brand_book_section**](AmICitedBrandBookApi.md#delete_brand_book_section) | **DELETE** /v2/amicited/brand-book/sections/{section_id} | Delete Brand Book Section
[**get_brand_book**](AmICitedBrandBookApi.md#get_brand_book) | **GET** /v2/amicited/brand-book | Get Brand Book
[**get_brand_book_section**](AmICitedBrandBookApi.md#get_brand_book_section) | **GET** /v2/amicited/brand-book/sections/{section_id} | Get Brand Book Section
[**get_brand_book_skill**](AmICitedBrandBookApi.md#get_brand_book_skill) | **GET** /v2/amicited/brand-book/skill | Get Brand Book Skill
[**save_brand_book_source**](AmICitedBrandBookApi.md#save_brand_book_source) | **POST** /v2/amicited/brand-book/source | Save Brand Book Source
[**update_brand_book_section**](AmICitedBrandBookApi.md#update_brand_book_section) | **PATCH** /v2/amicited/brand-book/sections/{section_id} | Update Brand Book Section


# **create_brand_book_section**
> BrandBookSection create_brand_book_section(workspace_id, brand_book_section_create_request)

Create Brand Book Section

Create a Brand Book section.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.brand_book_section import BrandBookSection
from flowhunt.models.brand_book_section_create_request import BrandBookSectionCreateRequest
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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    brand_book_section_create_request = flowhunt.BrandBookSectionCreateRequest() # BrandBookSectionCreateRequest | 

    try:
        # Create Brand Book Section
        api_response = api_instance.create_brand_book_section(workspace_id, brand_book_section_create_request)
        print("The response of AmICitedBrandBookApi->create_brand_book_section:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->create_brand_book_section: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **brand_book_section_create_request** | [**BrandBookSectionCreateRequest**](BrandBookSectionCreateRequest.md)|  | 

### Return type

[**BrandBookSection**](BrandBookSection.md)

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

# **delete_brand_book_section**
> delete_brand_book_section(section_id, domain_id, workspace_id)

Delete Brand Book Section

Delete a Brand Book section.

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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    section_id = 'section_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Brand Book Section
        api_instance.delete_brand_book_section(section_id, domain_id, workspace_id)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->delete_brand_book_section: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **section_id** | **str**|  | 
 **domain_id** | **str**|  | 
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

# **get_brand_book**
> BrandBookResponse get_brand_book(domain_id, workspace_id)

Get Brand Book

Return a domain's Brand Book sections and completeness.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.brand_book_response import BrandBookResponse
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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Brand Book
        api_response = api_instance.get_brand_book(domain_id, workspace_id)
        print("The response of AmICitedBrandBookApi->get_brand_book:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->get_brand_book: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BrandBookResponse**](BrandBookResponse.md)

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

# **get_brand_book_section**
> BrandBookSection get_brand_book_section(section_id, domain_id, workspace_id)

Get Brand Book Section

Get one Brand Book section.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.brand_book_section import BrandBookSection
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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    section_id = 'section_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Brand Book Section
        api_response = api_instance.get_brand_book_section(section_id, domain_id, workspace_id)
        print("The response of AmICitedBrandBookApi->get_brand_book_section:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->get_brand_book_section: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **section_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BrandBookSection**](BrandBookSection.md)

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

# **get_brand_book_skill**
> BrandBookSkillResponse get_brand_book_skill(domain_id, workspace_id)

Get Brand Book Skill

Return the rendered skill text agents read for this domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.brand_book_skill_response import BrandBookSkillResponse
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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Brand Book Skill
        api_response = api_instance.get_brand_book_skill(domain_id, workspace_id)
        print("The response of AmICitedBrandBookApi->get_brand_book_skill:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->get_brand_book_skill: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**BrandBookSkillResponse**](BrandBookSkillResponse.md)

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

# **save_brand_book_source**
> BrandBookSourceResponse save_brand_book_source(workspace_id, domain_id, file=file, text=text)

Save Brand Book Source

Save the brand's own material as the domain's `brand-source` section.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.brand_book_source_response import BrandBookSourceResponse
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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    file = 'file_example' # str | The brand's PDF (optional)
    text = 'text_example' # str | Pasted text instead of a PDF (optional)

    try:
        # Save Brand Book Source
        api_response = api_instance.save_brand_book_source(workspace_id, domain_id, file=file, text=text)
        print("The response of AmICitedBrandBookApi->save_brand_book_source:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->save_brand_book_source: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **file** | **str**| The brand&#39;s PDF | [optional] 
 **text** | **str**| Pasted text instead of a PDF | [optional] 

### Return type

[**BrandBookSourceResponse**](BrandBookSourceResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_brand_book_section**
> BrandBookSection update_brand_book_section(section_id, domain_id, workspace_id, brand_book_section_update_request)

Update Brand Book Section

Update the supplied fields of a Brand Book section.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.brand_book_section import BrandBookSection
from flowhunt.models.brand_book_section_update_request import BrandBookSectionUpdateRequest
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
    api_instance = flowhunt.AmICitedBrandBookApi(api_client)
    section_id = 'section_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    brand_book_section_update_request = flowhunt.BrandBookSectionUpdateRequest() # BrandBookSectionUpdateRequest | 

    try:
        # Update Brand Book Section
        api_response = api_instance.update_brand_book_section(section_id, domain_id, workspace_id, brand_book_section_update_request)
        print("The response of AmICitedBrandBookApi->update_brand_book_section:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedBrandBookApi->update_brand_book_section: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **section_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **brand_book_section_update_request** | [**BrandBookSectionUpdateRequest**](BrandBookSectionUpdateRequest.md)|  | 

### Return type

[**BrandBookSection**](BrandBookSection.md)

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

