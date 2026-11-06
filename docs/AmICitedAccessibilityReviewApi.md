# flowhunt.AmICitedAccessibilityReviewApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_a11y_review_page**](AmICitedAccessibilityReviewApi.md#check_a11y_review_page) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/check | Check A11Y Review Page
[**get_a11y_review_page**](AmICitedAccessibilityReviewApi.md#get_a11y_review_page) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/page | Get A11Y Review Page
[**list_a11y_reviews**](AmICitedAccessibilityReviewApi.md#list_a11y_reviews) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/pages | List A11Y Reviews
[**schedule_a11y_review**](AmICitedAccessibilityReviewApi.md#schedule_a11y_review) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/schedule | Schedule A11Y Review


# **check_a11y_review_page**
> A11yReviewReportResponse check_a11y_review_page(domain_id, workspace_id, url)

Check A11Y Review Page

Fetch + validate the accessibility tree of ``url`` now, and return it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.a11y_review_report_response import A11yReviewReportResponse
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
    api_instance = flowhunt.AmICitedAccessibilityReviewApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    url = 'url_example' # str | Page URL to (re-)review now

    try:
        # Check A11Y Review Page
        api_response = api_instance.check_a11y_review_page(domain_id, workspace_id, url)
        print("The response of AmICitedAccessibilityReviewApi->check_a11y_review_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAccessibilityReviewApi->check_a11y_review_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **url** | **str**| Page URL to (re-)review now | 

### Return type

[**A11yReviewReportResponse**](A11yReviewReportResponse.md)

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

# **get_a11y_review_page**
> A11yReviewReportResponse get_a11y_review_page(domain_id, workspace_id, url=url)

Get A11Y Review Page

Return the accessibility review for a page (homepage by default).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.a11y_review_report_response import A11yReviewReportResponse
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
    api_instance = flowhunt.AmICitedAccessibilityReviewApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    url = 'url_example' # str | Page to review; defaults to the domain homepage (optional)

    try:
        # Get A11Y Review Page
        api_response = api_instance.get_a11y_review_page(domain_id, workspace_id, url=url)
        print("The response of AmICitedAccessibilityReviewApi->get_a11y_review_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAccessibilityReviewApi->get_a11y_review_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **url** | **str**| Page to review; defaults to the domain homepage | [optional] 

### Return type

[**A11yReviewReportResponse**](A11yReviewReportResponse.md)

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

# **list_a11y_reviews**
> A11yReviewListResponse list_a11y_reviews(domain_id, workspace_id)

List A11Y Reviews

Return every stored accessibility review for the domain's host.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.a11y_review_list_response import A11yReviewListResponse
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
    api_instance = flowhunt.AmICitedAccessibilityReviewApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List A11Y Reviews
        api_response = api_instance.list_a11y_reviews(domain_id, workspace_id)
        print("The response of AmICitedAccessibilityReviewApi->list_a11y_reviews:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAccessibilityReviewApi->list_a11y_reviews: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**A11yReviewListResponse**](A11yReviewListResponse.md)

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

# **schedule_a11y_review**
> A11yReviewScheduleResponse schedule_a11y_review(domain_id, workspace_id, url=url)

Schedule A11Y Review

Schedule an async (singleton) accessibility re-check of a page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.a11y_review_schedule_response import A11yReviewScheduleResponse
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
    api_instance = flowhunt.AmICitedAccessibilityReviewApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    url = 'url_example' # str | Page to re-check; defaults to the domain homepage (optional)

    try:
        # Schedule A11Y Review
        api_response = api_instance.schedule_a11y_review(domain_id, workspace_id, url=url)
        print("The response of AmICitedAccessibilityReviewApi->schedule_a11y_review:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAccessibilityReviewApi->schedule_a11y_review: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **url** | **str**| Page to re-check; defaults to the domain homepage | [optional] 

### Return type

[**A11yReviewScheduleResponse**](A11yReviewScheduleResponse.md)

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

