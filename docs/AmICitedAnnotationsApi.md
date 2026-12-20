# flowhunt.AmICitedAnnotationsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_mutate_annotations**](AmICitedAnnotationsApi.md#bulk_mutate_annotations) | **POST** /v2/amicited/annotations/bulk | Bulk Mutate Annotations
[**close_annotation**](AmICitedAnnotationsApi.md#close_annotation) | **POST** /v2/amicited/annotations/{annotation_id}/close | Close Annotation
[**create_annotation**](AmICitedAnnotationsApi.md#create_annotation) | **POST** /v2/amicited/annotations | Create Annotation
[**delete_annotation**](AmICitedAnnotationsApi.md#delete_annotation) | **DELETE** /v2/amicited/annotations/{annotation_id} | Delete Annotation
[**get_annotation**](AmICitedAnnotationsApi.md#get_annotation) | **GET** /v2/amicited/annotations/{annotation_id} | Get Annotation
[**get_annotation_behaviour**](AmICitedAnnotationsApi.md#get_annotation_behaviour) | **GET** /v2/amicited/annotations/{annotation_id}/behaviour | Get Annotation Behaviour
[**get_annotation_metric_registry**](AmICitedAnnotationsApi.md#get_annotation_metric_registry) | **GET** /v2/amicited/annotations/metric-registry | Get Annotation Metric Registry
[**get_annotation_overlay**](AmICitedAnnotationsApi.md#get_annotation_overlay) | **GET** /v2/amicited/annotations/overlay | Get Annotation Overlay
[**get_annotation_progress**](AmICitedAnnotationsApi.md#get_annotation_progress) | **GET** /v2/amicited/annotations/{annotation_id}/progress | Get Annotation Progress
[**get_annotation_sparklines**](AmICitedAnnotationsApi.md#get_annotation_sparklines) | **GET** /v2/amicited/annotations/sparklines | Get Annotation Sparklines
[**list_annotations**](AmICitedAnnotationsApi.md#list_annotations) | **GET** /v2/amicited/annotations | List Annotations
[**reopen_annotation**](AmICitedAnnotationsApi.md#reopen_annotation) | **POST** /v2/amicited/annotations/{annotation_id}/reopen | Reopen Annotation
[**resolve_annotation_checkpoint**](AmICitedAnnotationsApi.md#resolve_annotation_checkpoint) | **POST** /v2/amicited/annotations/{annotation_id}/checkpoints/{checkpoint_id}/resolve | Resolve Annotation Checkpoint
[**update_annotation**](AmICitedAnnotationsApi.md#update_annotation) | **PATCH** /v2/amicited/annotations/{annotation_id} | Update Annotation


# **bulk_mutate_annotations**
> AnnotationBulkResponse bulk_mutate_annotations(workspace_id, domain_id, annotation_bulk_request)

Bulk Mutate Annotations

Apply one mutation to a bounded annotation selection.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_bulk_request import AnnotationBulkRequest
from flowhunt.models.annotation_bulk_response import AnnotationBulkResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    annotation_bulk_request = flowhunt.AnnotationBulkRequest() # AnnotationBulkRequest | 

    try:
        # Bulk Mutate Annotations
        api_response = api_instance.bulk_mutate_annotations(workspace_id, domain_id, annotation_bulk_request)
        print("The response of AmICitedAnnotationsApi->bulk_mutate_annotations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->bulk_mutate_annotations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **annotation_bulk_request** | [**AnnotationBulkRequest**](AnnotationBulkRequest.md)|  | 

### Return type

[**AnnotationBulkResponse**](AnnotationBulkResponse.md)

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

# **close_annotation**
> AnnotationDetailResponse close_annotation(annotation_id, workspace_id, domain_id, annotation_close_request)

Close Annotation

Close an annotation with a human Passed or Failed judgement.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_close_request import AnnotationCloseRequest
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    annotation_close_request = flowhunt.AnnotationCloseRequest() # AnnotationCloseRequest | 

    try:
        # Close Annotation
        api_response = api_instance.close_annotation(annotation_id, workspace_id, domain_id, annotation_close_request)
        print("The response of AmICitedAnnotationsApi->close_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->close_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **annotation_close_request** | [**AnnotationCloseRequest**](AnnotationCloseRequest.md)|  | 

### Return type

[**AnnotationDetailResponse**](AnnotationDetailResponse.md)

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

# **create_annotation**
> AnnotationDetailResponse create_annotation(workspace_id, domain_id, annotation_create_request)

Create Annotation

Create an annotation with optional nested expectations.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_create_request import AnnotationCreateRequest
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    annotation_create_request = flowhunt.AnnotationCreateRequest() # AnnotationCreateRequest | 

    try:
        # Create Annotation
        api_response = api_instance.create_annotation(workspace_id, domain_id, annotation_create_request)
        print("The response of AmICitedAnnotationsApi->create_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->create_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **annotation_create_request** | [**AnnotationCreateRequest**](AnnotationCreateRequest.md)|  | 

### Return type

[**AnnotationDetailResponse**](AnnotationDetailResponse.md)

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

# **delete_annotation**
> delete_annotation(annotation_id, workspace_id, domain_id, annotation_delete_request)

Delete Annotation

Soft-delete an annotation after explicit confirmation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_delete_request import AnnotationDeleteRequest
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    annotation_delete_request = flowhunt.AnnotationDeleteRequest() # AnnotationDeleteRequest | 

    try:
        # Delete Annotation
        api_instance.delete_annotation(annotation_id, workspace_id, domain_id, annotation_delete_request)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->delete_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **annotation_delete_request** | [**AnnotationDeleteRequest**](AnnotationDeleteRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_annotation**
> AnnotationDetailResponse get_annotation(annotation_id, workspace_id, domain_id)

Get Annotation

Return complete annotation detail and history.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Annotation
        api_response = api_instance.get_annotation(annotation_id, workspace_id, domain_id)
        print("The response of AmICitedAnnotationsApi->get_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->get_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AnnotationDetailResponse**](AnnotationDetailResponse.md)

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

# **get_annotation_behaviour**
> AnnotationBehaviourResponse get_annotation_behaviour(annotation_id, workspace_id, domain_id)

Get Annotation Behaviour

Return Clarity visitor behaviour before and after the annotated change.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_behaviour_response import AnnotationBehaviourResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Annotation Behaviour
        api_response = api_instance.get_annotation_behaviour(annotation_id, workspace_id, domain_id)
        print("The response of AmICitedAnnotationsApi->get_annotation_behaviour:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->get_annotation_behaviour: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AnnotationBehaviourResponse**](AnnotationBehaviourResponse.md)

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

# **get_annotation_metric_registry**
> AnnotationMetricRegistryResponse get_annotation_metric_registry(scope_type, workspace_id, domain_id)

Get Annotation Metric Registry

Return metrics available for this domain and scope.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_metric_registry_response import AnnotationMetricRegistryResponse
from flowhunt.models.annotation_scope_type import AnnotationScopeType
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    scope_type = flowhunt.AnnotationScopeType() # AnnotationScopeType | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Annotation Metric Registry
        api_response = api_instance.get_annotation_metric_registry(scope_type, workspace_id, domain_id)
        print("The response of AmICitedAnnotationsApi->get_annotation_metric_registry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->get_annotation_metric_registry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope_type** | [**AnnotationScopeType**](.md)|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AnnotationMetricRegistryResponse**](AnnotationMetricRegistryResponse.md)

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

# **get_annotation_overlay**
> AnnotationOverlayResponse get_annotation_overlay(workspace_id, domain_id, start, end, scope_type=scope_type, scope_value=scope_value, metric_keys=metric_keys)

Get Annotation Overlay

Return thin annotations overlapping the requested chart range and scope.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_overlay_response import AnnotationOverlayResponse
from flowhunt.models.annotation_scope_type import AnnotationScopeType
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    start = '2013-10-20' # date | 
    end = '2013-10-20' # date | 
    scope_type = flowhunt.AnnotationScopeType() # AnnotationScopeType |  (optional)
    scope_value = 'scope_value_example' # str |  (optional)
    metric_keys = ['metric_keys_example'] # List[str] |  (optional)

    try:
        # Get Annotation Overlay
        api_response = api_instance.get_annotation_overlay(workspace_id, domain_id, start, end, scope_type=scope_type, scope_value=scope_value, metric_keys=metric_keys)
        print("The response of AmICitedAnnotationsApi->get_annotation_overlay:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->get_annotation_overlay: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **start** | **date**|  | 
 **end** | **date**|  | 
 **scope_type** | [**AnnotationScopeType**](.md)|  | [optional] 
 **scope_value** | **str**|  | [optional] 
 **metric_keys** | [**List[str]**](str.md)|  | [optional] 

### Return type

[**AnnotationOverlayResponse**](AnnotationOverlayResponse.md)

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

# **get_annotation_progress**
> AnnotationProgressResponse get_annotation_progress(annotation_id, workspace_id, domain_id)

Get Annotation Progress

Return read-only in-flight checkpoint timelines.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_progress_response import AnnotationProgressResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Get Annotation Progress
        api_response = api_instance.get_annotation_progress(annotation_id, workspace_id, domain_id)
        print("The response of AmICitedAnnotationsApi->get_annotation_progress:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->get_annotation_progress: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AnnotationProgressResponse**](AnnotationProgressResponse.md)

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

# **get_annotation_sparklines**
> AnnotationSparklinesResponse get_annotation_sparklines(workspace_id, domain_id, annotation_id)

Get Annotation Sparklines

Measure a page capped at 25 annotations.

A full page costs 25 annotation progress measurements, ordinarily about one
warehouse metric read per progress row. The existing optional history/context
read can add another warehouse read per progress row.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_sparklines_response import AnnotationSparklinesResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    annotation_id = ['annotation_id_example'] # List[str] | 

    try:
        # Get Annotation Sparklines
        api_response = api_instance.get_annotation_sparklines(workspace_id, domain_id, annotation_id)
        print("The response of AmICitedAnnotationsApi->get_annotation_sparklines:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->get_annotation_sparklines: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **annotation_id** | [**List[str]**](str.md)|  | 

### Return type

[**AnnotationSparklinesResponse**](AnnotationSparklinesResponse.md)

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

# **list_annotations**
> AnnotationListResponse list_annotations(workspace_id, domain_id, scope_type=scope_type, scope_value=scope_value, category=category, created_by=created_by, metric_key=metric_key, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to, outcome=outcome, status=status, result=result, needs_review=needs_review, search=search, sort=sort, page=page, page_size=page_size)

List Annotations

Return the filtered, paginated annotation management list.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_category import AnnotationCategory
from flowhunt.models.annotation_list_response import AnnotationListResponse
from flowhunt.models.annotation_outcome import AnnotationOutcome
from flowhunt.models.annotation_result import AnnotationResult
from flowhunt.models.annotation_scope_type import AnnotationScopeType
from flowhunt.models.annotation_sort import AnnotationSort
from flowhunt.models.annotation_status import AnnotationStatus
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    scope_type = flowhunt.AnnotationScopeType() # AnnotationScopeType |  (optional)
    scope_value = 'scope_value_example' # str |  (optional)
    category = flowhunt.AnnotationCategory() # AnnotationCategory |  (optional)
    created_by = 'created_by_example' # str |  (optional)
    metric_key = 'metric_key_example' # str |  (optional)
    event_from = '2013-10-20' # date |  (optional)
    event_to = '2013-10-20' # date |  (optional)
    evaluate_from = '2013-10-20' # date |  (optional)
    evaluate_to = '2013-10-20' # date |  (optional)
    outcome = [flowhunt.AnnotationOutcome()] # List[AnnotationOutcome] |  (optional)
    status = flowhunt.AnnotationStatus() # AnnotationStatus |  (optional)
    result = flowhunt.AnnotationResult() # AnnotationResult |  (optional)
    needs_review = True # bool |  (optional)
    search = 'search_example' # str | Case-insensitive substring of the title or note. (optional)
    sort = flowhunt.AnnotationSort() # AnnotationSort |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Annotations
        api_response = api_instance.list_annotations(workspace_id, domain_id, scope_type=scope_type, scope_value=scope_value, category=category, created_by=created_by, metric_key=metric_key, event_from=event_from, event_to=event_to, evaluate_from=evaluate_from, evaluate_to=evaluate_to, outcome=outcome, status=status, result=result, needs_review=needs_review, search=search, sort=sort, page=page, page_size=page_size)
        print("The response of AmICitedAnnotationsApi->list_annotations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->list_annotations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **scope_type** | [**AnnotationScopeType**](.md)|  | [optional] 
 **scope_value** | **str**|  | [optional] 
 **category** | [**AnnotationCategory**](.md)|  | [optional] 
 **created_by** | **str**|  | [optional] 
 **metric_key** | **str**|  | [optional] 
 **event_from** | **date**|  | [optional] 
 **event_to** | **date**|  | [optional] 
 **evaluate_from** | **date**|  | [optional] 
 **evaluate_to** | **date**|  | [optional] 
 **outcome** | [**List[AnnotationOutcome]**](AnnotationOutcome.md)|  | [optional] 
 **status** | [**AnnotationStatus**](.md)|  | [optional] 
 **result** | [**AnnotationResult**](.md)|  | [optional] 
 **needs_review** | **bool**|  | [optional] 
 **search** | **str**| Case-insensitive substring of the title or note. | [optional] 
 **sort** | [**AnnotationSort**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**AnnotationListResponse**](AnnotationListResponse.md)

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

# **reopen_annotation**
> AnnotationDetailResponse reopen_annotation(annotation_id, workspace_id, domain_id)

Reopen Annotation

Clear an annotation's human closing judgement.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # Reopen Annotation
        api_response = api_instance.reopen_annotation(annotation_id, workspace_id, domain_id)
        print("The response of AmICitedAnnotationsApi->reopen_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->reopen_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AnnotationDetailResponse**](AnnotationDetailResponse.md)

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

# **resolve_annotation_checkpoint**
> AnnotationDetailResponse resolve_annotation_checkpoint(annotation_id, checkpoint_id, workspace_id, domain_id, annotation_resolve_request)

Resolve Annotation Checkpoint

Manually resolve a checkpoint while retaining its automatic result.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse
from flowhunt.models.annotation_resolve_request import AnnotationResolveRequest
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    checkpoint_id = 'checkpoint_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    annotation_resolve_request = flowhunt.AnnotationResolveRequest() # AnnotationResolveRequest | 

    try:
        # Resolve Annotation Checkpoint
        api_response = api_instance.resolve_annotation_checkpoint(annotation_id, checkpoint_id, workspace_id, domain_id, annotation_resolve_request)
        print("The response of AmICitedAnnotationsApi->resolve_annotation_checkpoint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->resolve_annotation_checkpoint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **checkpoint_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **annotation_resolve_request** | [**AnnotationResolveRequest**](AnnotationResolveRequest.md)|  | 

### Return type

[**AnnotationDetailResponse**](AnnotationDetailResponse.md)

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

# **update_annotation**
> AnnotationDetailResponse update_annotation(annotation_id, workspace_id, domain_id, annotation_update_request)

Update Annotation

Edit an annotation without changing its producer identity.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse
from flowhunt.models.annotation_update_request import AnnotationUpdateRequest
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
    api_instance = flowhunt.AmICitedAnnotationsApi(api_client)
    annotation_id = 'annotation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope
    annotation_update_request = flowhunt.AnnotationUpdateRequest() # AnnotationUpdateRequest | 

    try:
        # Update Annotation
        api_response = api_instance.update_annotation(annotation_id, workspace_id, domain_id, annotation_update_request)
        print("The response of AmICitedAnnotationsApi->update_annotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedAnnotationsApi->update_annotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **annotation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 
 **annotation_update_request** | [**AnnotationUpdateRequest**](AnnotationUpdateRequest.md)|  | 

### Return type

[**AnnotationDetailResponse**](AnnotationDetailResponse.md)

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

