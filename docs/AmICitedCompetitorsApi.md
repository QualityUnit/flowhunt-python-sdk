# flowhunt.AmICitedCompetitorsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_create_amicited_competitors**](AmICitedCompetitorsApi.md#bulk_create_amicited_competitors) | **POST** /v2/amicited/competitors/bulk | Bulk Create Amicited Competitors
[**create_amicited_brand_override**](AmICitedCompetitorsApi.md#create_amicited_brand_override) | **POST** /v2/amicited/domains/{domain_id}/brand-overrides | Create Amicited Brand Override
[**create_amicited_competitor**](AmICitedCompetitorsApi.md#create_amicited_competitor) | **POST** /v2/amicited/competitors/create | Create Amicited Competitor
[**delete_amicited_brand_override**](AmICitedCompetitorsApi.md#delete_amicited_brand_override) | **DELETE** /v2/amicited/domains/{domain_id}/brand-overrides/{override_id} | Delete Amicited Brand Override
[**delete_amicited_competitor**](AmICitedCompetitorsApi.md#delete_amicited_competitor) | **DELETE** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Delete Amicited Competitor
[**list_amicited_brand_overrides**](AmICitedCompetitorsApi.md#list_amicited_brand_overrides) | **GET** /v2/amicited/domains/{domain_id}/brand-overrides | List Amicited Brand Overrides
[**list_amicited_competitor_candidates**](AmICitedCompetitorsApi.md#list_amicited_competitor_candidates) | **GET** /v2/amicited/competitors/candidates | List Amicited Competitor Candidates
[**list_amicited_competitors**](AmICitedCompetitorsApi.md#list_amicited_competitors) | **GET** /v2/amicited/competitors | List Amicited Competitors
[**update_amicited_competitor**](AmICitedCompetitorsApi.md#update_amicited_competitor) | **PUT** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Update Amicited Competitor


# **bulk_create_amicited_competitors**
> List[AmICitedCompetitorResponse] bulk_create_amicited_competitors(workspace_id, domain_id, am_i_cited_competitor_bulk_create_request)

Bulk Create Amicited Competitors

Bulk-create AmICited competitors for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_competitor_bulk_create_request import AmICitedCompetitorBulkCreateRequest
from flowhunt.models.am_i_cited_competitor_response import AmICitedCompetitorResponse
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain to add competitors to
    am_i_cited_competitor_bulk_create_request = flowhunt.AmICitedCompetitorBulkCreateRequest() # AmICitedCompetitorBulkCreateRequest | 

    try:
        # Bulk Create Amicited Competitors
        api_response = api_instance.bulk_create_amicited_competitors(workspace_id, domain_id, am_i_cited_competitor_bulk_create_request)
        print("The response of AmICitedCompetitorsApi->bulk_create_amicited_competitors:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->bulk_create_amicited_competitors: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain to add competitors to | 
 **am_i_cited_competitor_bulk_create_request** | [**AmICitedCompetitorBulkCreateRequest**](AmICitedCompetitorBulkCreateRequest.md)|  | 

### Return type

[**List[AmICitedCompetitorResponse]**](AmICitedCompetitorResponse.md)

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

# **create_amicited_brand_override**
> AmICitedBrandOverrideResponse create_amicited_brand_override(domain_id, workspace_id, am_i_cited_brand_override_create_request)

Create Amicited Brand Override

Merge a brand into another, or never suggest it as a competitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_brand_override_create_request import AmICitedBrandOverrideCreateRequest
from flowhunt.models.am_i_cited_brand_override_response import AmICitedBrandOverrideResponse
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_brand_override_create_request = flowhunt.AmICitedBrandOverrideCreateRequest() # AmICitedBrandOverrideCreateRequest | 

    try:
        # Create Amicited Brand Override
        api_response = api_instance.create_amicited_brand_override(domain_id, workspace_id, am_i_cited_brand_override_create_request)
        print("The response of AmICitedCompetitorsApi->create_amicited_brand_override:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->create_amicited_brand_override: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **am_i_cited_brand_override_create_request** | [**AmICitedBrandOverrideCreateRequest**](AmICitedBrandOverrideCreateRequest.md)|  | 

### Return type

[**AmICitedBrandOverrideResponse**](AmICitedBrandOverrideResponse.md)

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

# **create_amicited_competitor**
> AmICitedCompetitorResponse create_amicited_competitor(workspace_id, domain_id, am_i_cited_competitor_create_request)

Create Amicited Competitor

Create an AmICited competitor for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_competitor_create_request import AmICitedCompetitorCreateRequest
from flowhunt.models.am_i_cited_competitor_response import AmICitedCompetitorResponse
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain to add the competitor to
    am_i_cited_competitor_create_request = flowhunt.AmICitedCompetitorCreateRequest() # AmICitedCompetitorCreateRequest | 

    try:
        # Create Amicited Competitor
        api_response = api_instance.create_amicited_competitor(workspace_id, domain_id, am_i_cited_competitor_create_request)
        print("The response of AmICitedCompetitorsApi->create_amicited_competitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->create_amicited_competitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain to add the competitor to | 
 **am_i_cited_competitor_create_request** | [**AmICitedCompetitorCreateRequest**](AmICitedCompetitorCreateRequest.md)|  | 

### Return type

[**AmICitedCompetitorResponse**](AmICitedCompetitorResponse.md)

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

# **delete_amicited_brand_override**
> Completed delete_amicited_brand_override(domain_id, override_id, workspace_id)

Delete Amicited Brand Override

Undo a merge or hide.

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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    override_id = 'override_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Amicited Brand Override
        api_response = api_instance.delete_amicited_brand_override(domain_id, override_id, workspace_id)
        print("The response of AmICitedCompetitorsApi->delete_amicited_brand_override:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->delete_amicited_brand_override: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **override_id** | **str**|  | 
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

# **delete_amicited_competitor**
> Completed delete_amicited_competitor(competitor_id, domain_id, workspace_id)

Delete Amicited Competitor

Delete an AmICited competitor.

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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    competitor_id = 'competitor_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Amicited Competitor
        api_response = api_instance.delete_amicited_competitor(competitor_id, domain_id, workspace_id)
        print("The response of AmICitedCompetitorsApi->delete_amicited_competitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->delete_amicited_competitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **competitor_id** | **str**|  | 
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

# **list_amicited_brand_overrides**
> AmICitedBrandOverrideListResponse list_amicited_brand_overrides(domain_id, workspace_id)

List Amicited Brand Overrides

List the domain's merged and hidden brands.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_brand_override_list_response import AmICitedBrandOverrideListResponse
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Amicited Brand Overrides
        api_response = api_instance.list_amicited_brand_overrides(domain_id, workspace_id)
        print("The response of AmICitedCompetitorsApi->list_amicited_brand_overrides:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->list_amicited_brand_overrides: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AmICitedBrandOverrideListResponse**](AmICitedBrandOverrideListResponse.md)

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

# **list_amicited_competitor_candidates**
> AmICitedCompetitorCandidatesResponse list_amicited_competitor_candidates(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country)

List Amicited Competitor Candidates

Untracked brands AI answers name beside this domain or its tracked
competitors, strongest first (a co-cited answer counts twice), with their
prompts and engines (#9844).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_competitor_candidates_response import AmICitedCompetitorCandidatesResponse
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain to find rivals for
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Restrict to one AI provider. Omit for all providers. (optional)
    country = 'country_example' # str | Restrict to one tracking country (ISO alpha-2). (optional)

    try:
        # List Amicited Competitor Candidates
        api_response = api_instance.list_amicited_competitor_candidates(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country)
        print("The response of AmICitedCompetitorsApi->list_amicited_competitor_candidates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->list_amicited_competitor_candidates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain to find rivals for | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Restrict to one AI provider. Omit for all providers. | [optional] 
 **country** | **str**| Restrict to one tracking country (ISO alpha-2). | [optional] 

### Return type

[**AmICitedCompetitorCandidatesResponse**](AmICitedCompetitorCandidatesResponse.md)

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

# **list_amicited_competitors**
> AmICitedCompetitorListResponse list_amicited_competitors(workspace_id, domain_id)

List Amicited Competitors

List the AmICited competitors for a domain.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_competitor_list_response import AmICitedCompetitorListResponse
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain to list competitors for

    try:
        # List Amicited Competitors
        api_response = api_instance.list_amicited_competitors(workspace_id, domain_id)
        print("The response of AmICitedCompetitorsApi->list_amicited_competitors:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->list_amicited_competitors: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain to list competitors for | 

### Return type

[**AmICitedCompetitorListResponse**](AmICitedCompetitorListResponse.md)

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

# **update_amicited_competitor**
> AmICitedCompetitorResponse update_amicited_competitor(competitor_id, domain_id, workspace_id, am_i_cited_competitor_update_request)

Update Amicited Competitor

Update an AmICited competitor.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_competitor_response import AmICitedCompetitorResponse
from flowhunt.models.am_i_cited_competitor_update_request import AmICitedCompetitorUpdateRequest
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
    api_instance = flowhunt.AmICitedCompetitorsApi(api_client)
    competitor_id = 'competitor_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_competitor_update_request = flowhunt.AmICitedCompetitorUpdateRequest() # AmICitedCompetitorUpdateRequest | 

    try:
        # Update Amicited Competitor
        api_response = api_instance.update_amicited_competitor(competitor_id, domain_id, workspace_id, am_i_cited_competitor_update_request)
        print("The response of AmICitedCompetitorsApi->update_amicited_competitor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedCompetitorsApi->update_amicited_competitor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **competitor_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **am_i_cited_competitor_update_request** | [**AmICitedCompetitorUpdateRequest**](AmICitedCompetitorUpdateRequest.md)|  | 

### Return type

[**AmICitedCompetitorResponse**](AmICitedCompetitorResponse.md)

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

