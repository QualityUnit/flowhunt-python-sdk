# flowhunt.AmICitedLinkBuildingApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**apply_now**](AmICitedLinkBuildingApi.md#apply_now) | **POST** /v2/amicited/domains/{domain_id}/link-building/apply | Apply Now
[**create_rule**](AmICitedLinkBuildingApi.md#create_rule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules | Create Rule
[**delete_rule**](AmICitedLinkBuildingApi.md#delete_rule) | **DELETE** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Delete Rule
[**delete_rules_bulk**](AmICitedLinkBuildingApi.md#delete_rules_bulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-delete | Delete Rules Bulk
[**disable_suggestion**](AmICitedLinkBuildingApi.md#disable_suggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/disable | Disable Suggestion
[**enable_suggestion**](AmICitedLinkBuildingApi.md#enable_suggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/enable | Enable Suggestion
[**export_placements**](AmICitedLinkBuildingApi.md#export_placements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements/export | Export Placements
[**export_rules**](AmICitedLinkBuildingApi.md#export_rules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/export | Export Rules
[**export_runs**](AmICitedLinkBuildingApi.md#export_runs) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs/export | Export Runs
[**export_suggestions**](AmICitedLinkBuildingApi.md#export_suggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/export | Export Suggestions
[**generate_now**](AmICitedLinkBuildingApi.md#generate_now) | **POST** /v2/amicited/domains/{domain_id}/link-building/generate | Generate Now
[**get_capacity**](AmICitedLinkBuildingApi.md#get_capacity) | **GET** /v2/amicited/domains/{domain_id}/link-building/capacity | Get Capacity
[**get_rule**](AmICitedLinkBuildingApi.md#get_rule) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Get Rule
[**get_settings**](AmICitedLinkBuildingApi.md#get_settings) | **GET** /v2/amicited/domains/{domain_id}/link-building/settings | Get Settings
[**import_rules_csv**](AmICitedLinkBuildingApi.md#import_rules_csv) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/import | Import Rules Csv
[**list_locales**](AmICitedLinkBuildingApi.md#list_locales) | **GET** /v2/amicited/domains/{domain_id}/link-building/locales | List Locales
[**list_placements**](AmICitedLinkBuildingApi.md#list_placements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements | List Placements
[**list_rules**](AmICitedLinkBuildingApi.md#list_rules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules | List Rules
[**list_runs**](AmICitedLinkBuildingApi.md#list_runs) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs | List Runs
[**list_suggestions**](AmICitedLinkBuildingApi.md#list_suggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions | List Suggestions
[**pause_rule**](AmICitedLinkBuildingApi.md#pause_rule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/pause | Pause Rule
[**preview_url**](AmICitedLinkBuildingApi.md#preview_url) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/preview | Preview Url
[**refresh_page_suggestions**](AmICitedLinkBuildingApi.md#refresh_page_suggestions) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/pages/refresh | Refresh Page Suggestions
[**remove_all**](AmICitedLinkBuildingApi.md#remove_all) | **POST** /v2/amicited/domains/{domain_id}/link-building/remove | Remove All
[**resume_rule**](AmICitedLinkBuildingApi.md#resume_rule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/resume | Resume Rule
[**set_rules_locale_bulk**](AmICitedLinkBuildingApi.md#set_rules_locale_bulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-locale | Set Rules Locale Bulk
[**set_rules_priority_bulk**](AmICitedLinkBuildingApi.md#set_rules_priority_bulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-priority | Set Rules Priority Bulk
[**set_rules_status_bulk**](AmICitedLinkBuildingApi.md#set_rules_status_bulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-status | Set Rules Status Bulk
[**set_suggestions_enabled_bulk**](AmICitedLinkBuildingApi.md#set_suggestions_enabled_bulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/bulk-enabled | Set Suggestions Enabled Bulk
[**update_rule**](AmICitedLinkBuildingApi.md#update_rule) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Update Rule
[**update_settings**](AmICitedLinkBuildingApi.md#update_settings) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/settings | Update Settings


# **apply_now**
> Completed apply_now(domain_id, workspace_id)

Apply Now

Queue a full apply run over the connected shop.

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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Apply Now
        api_response = api_instance.apply_now(domain_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->apply_now:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->apply_now: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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

# **create_rule**
> LinkRuleSchema create_rule(domain_id, workspace_id, link_rule_create_request)

Create Rule

Create one keyword-to-URL rule.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_create_request import LinkRuleCreateRequest
from flowhunt.models.link_rule_schema import LinkRuleSchema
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_rule_create_request = flowhunt.LinkRuleCreateRequest() # LinkRuleCreateRequest | 

    try:
        # Create Rule
        api_response = api_instance.create_rule(domain_id, workspace_id, link_rule_create_request)
        print("The response of AmICitedLinkBuildingApi->create_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->create_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_rule_create_request** | [**LinkRuleCreateRequest**](LinkRuleCreateRequest.md)|  | 

### Return type

[**LinkRuleSchema**](LinkRuleSchema.md)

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

# **delete_rule**
> Completed delete_rule(domain_id, rule_id, workspace_id)

Delete Rule

Delete one rule.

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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    rule_id = 'rule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Rule
        api_response = api_instance.delete_rule(domain_id, rule_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->delete_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->delete_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **rule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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

# **delete_rules_bulk**
> LinkRuleBulkResultResponse delete_rules_bulk(domain_id, workspace_id, link_rule_bulk_ids_request)

Delete Rules Bulk

Delete many rules at once, by id or by filter (POST so the id list or
filter travels in the body).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_bulk_ids_request import LinkRuleBulkIdsRequest
from flowhunt.models.link_rule_bulk_result_response import LinkRuleBulkResultResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_rule_bulk_ids_request = flowhunt.LinkRuleBulkIdsRequest() # LinkRuleBulkIdsRequest | 

    try:
        # Delete Rules Bulk
        api_response = api_instance.delete_rules_bulk(domain_id, workspace_id, link_rule_bulk_ids_request)
        print("The response of AmICitedLinkBuildingApi->delete_rules_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->delete_rules_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_rule_bulk_ids_request** | [**LinkRuleBulkIdsRequest**](LinkRuleBulkIdsRequest.md)|  | 

### Return type

[**LinkRuleBulkResultResponse**](LinkRuleBulkResultResponse.md)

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

# **disable_suggestion**
> AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema disable_suggestion(domain_id, suggestion_id, workspace_id)

Disable Suggestion

Take one suggestion out of the next apply run without deleting it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema import AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    suggestion_id = 'suggestion_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Disable Suggestion
        api_response = api_instance.disable_suggestion(domain_id, suggestion_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->disable_suggestion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->disable_suggestion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **suggestion_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema**](AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md)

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

# **enable_suggestion**
> AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema enable_suggestion(domain_id, suggestion_id, workspace_id)

Enable Suggestion

Turn one suggestion back on before the next apply run.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema import AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    suggestion_id = 'suggestion_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Enable Suggestion
        api_response = api_instance.enable_suggestion(domain_id, suggestion_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->enable_suggestion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->enable_suggestion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **suggestion_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema**](AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md)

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

# **export_placements**
> LinkPlacementListResponse export_placements(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

Export Placements

Return every placement the filter matches, unpaged, for CSV export.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_placement_list_response import LinkPlacementListResponse
from flowhunt.models.link_placement_sort import LinkPlacementSort
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    sort = flowhunt.LinkPlacementSort() # LinkPlacementSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # Export Placements
        api_response = api_instance.export_placements(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->export_placements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->export_placements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **sort** | [**LinkPlacementSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkPlacementListResponse**](LinkPlacementListResponse.md)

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

# **export_rules**
> LinkRuleListResponse export_rules(domain_id, workspace_id, filter=filter, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

Export Rules

Return every rule the filter matches, unpaged, for the table's CSV export.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_list_response import LinkRuleListResponse
from flowhunt.models.link_rule_sort import LinkRuleSort
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    sort = flowhunt.LinkRuleSort() # LinkRuleSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # Export Rules
        api_response = api_instance.export_rules(domain_id, workspace_id, filter=filter, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->export_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->export_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **sort** | [**LinkRuleSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkRuleListResponse**](LinkRuleListResponse.md)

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

# **export_runs**
> LinkRunListResponse export_runs(domain_id, workspace_id, filter=filter, started_after=started_after, started_before=started_before, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

Export Runs

Return every run the filter matches, unpaged, for the table's CSV export.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
from flowhunt.models.link_run_list_response import LinkRunListResponse
from flowhunt.models.link_run_sort import LinkRunSort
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    started_after = '2013-10-20' # date |  (optional)
    started_before = '2013-10-20' # date |  (optional)
    sort = flowhunt.LinkRunSort() # LinkRunSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # Export Runs
        api_response = api_instance.export_runs(domain_id, workspace_id, filter=filter, started_after=started_after, started_before=started_before, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->export_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->export_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **started_after** | **date**|  | [optional] 
 **started_before** | **date**|  | [optional] 
 **sort** | [**LinkRunSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkRunListResponse**](LinkRunListResponse.md)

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

# **export_suggestions**
> LinkSuggestionListResponse export_suggestions(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

Export Suggestions

Return every suggestion the filter matches, unpaged, for CSV export.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
from flowhunt.models.link_suggestion_list_response import LinkSuggestionListResponse
from flowhunt.models.link_suggestion_sort import LinkSuggestionSort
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    sort = flowhunt.LinkSuggestionSort() # LinkSuggestionSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # Export Suggestions
        api_response = api_instance.export_suggestions(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->export_suggestions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->export_suggestions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **sort** | [**LinkSuggestionSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkSuggestionListResponse**](LinkSuggestionListResponse.md)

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

# **generate_now**
> Completed generate_now(domain_id, workspace_id)

Generate Now

Queue a walk that finds what the rules would write, without writing it.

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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Generate Now
        api_response = api_instance.generate_now(domain_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->generate_now:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->generate_now: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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

# **get_capacity**
> LinkRuleCapacityResponse get_capacity(domain_id, workspace_id)

Get Capacity

Return the workspace's rule count against its plan cap.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_capacity_response import LinkRuleCapacityResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Capacity
        api_response = api_instance.get_capacity(domain_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->get_capacity:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->get_capacity: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkRuleCapacityResponse**](LinkRuleCapacityResponse.md)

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

# **get_rule**
> LinkRuleSchema get_rule(domain_id, rule_id, workspace_id)

Get Rule

Return one rule.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_schema import LinkRuleSchema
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    rule_id = 'rule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Rule
        api_response = api_instance.get_rule(domain_id, rule_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->get_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->get_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **rule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkRuleSchema**](LinkRuleSchema.md)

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

# **get_settings**
> LinkBuildingSettingsResponse get_settings(domain_id, workspace_id)

Get Settings

Return the domain's link building switch, policy and counters.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_building_settings_response import LinkBuildingSettingsResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Settings
        api_response = api_instance.get_settings(domain_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->get_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->get_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkBuildingSettingsResponse**](LinkBuildingSettingsResponse.md)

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

# **import_rules_csv**
> LinkRuleImportStartResponse import_rules_csv(domain_id, workspace_id, file)

Import Rules Csv

Upload a CSV of rules; insertion runs in a background Celery task.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_import_start_response import LinkRuleImportStartResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    file = None # bytearray | 

    try:
        # Import Rules Csv
        api_response = api_instance.import_rules_csv(domain_id, workspace_id, file)
        print("The response of AmICitedLinkBuildingApi->import_rules_csv:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->import_rules_csv: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **file** | **bytearray**|  | 

### Return type

[**LinkRuleImportStartResponse**](LinkRuleImportStartResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_locales**
> LinkLocalesResponse list_locales(domain_id, workspace_id)

List Locales

Return the connected shop's locales for the rule editor's dropdown.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_locales_response import LinkLocalesResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Locales
        api_response = api_instance.list_locales(domain_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->list_locales:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->list_locales: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkLocalesResponse**](LinkLocalesResponse.md)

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

# **list_placements**
> LinkPlacementListResponse list_placements(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

List Placements

Return one filtered page of the shop resources carrying links.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_placement_list_response import LinkPlacementListResponse
from flowhunt.models.link_placement_sort import LinkPlacementSort
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    sort = flowhunt.LinkPlacementSort() # LinkPlacementSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Placements
        api_response = api_instance.list_placements(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->list_placements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->list_placements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **sort** | [**LinkPlacementSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkPlacementListResponse**](LinkPlacementListResponse.md)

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

# **list_rules**
> LinkRuleListResponse list_rules(domain_id, workspace_id, filter=filter, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

List Rules

Return one filtered page of a domain's link rules.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_list_response import LinkRuleListResponse
from flowhunt.models.link_rule_sort import LinkRuleSort
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    sort = flowhunt.LinkRuleSort() # LinkRuleSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Rules
        api_response = api_instance.list_rules(domain_id, workspace_id, filter=filter, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->list_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->list_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **sort** | [**LinkRuleSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkRuleListResponse**](LinkRuleListResponse.md)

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

# **list_runs**
> LinkRunListResponse list_runs(domain_id, workspace_id, filter=filter, started_after=started_after, started_before=started_before, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

List Runs

Return one filtered page of a domain's runs for the Runs tab.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
from flowhunt.models.link_run_list_response import LinkRunListResponse
from flowhunt.models.link_run_sort import LinkRunSort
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    started_after = '2013-10-20' # date |  (optional)
    started_before = '2013-10-20' # date |  (optional)
    sort = flowhunt.LinkRunSort() # LinkRunSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Runs
        api_response = api_instance.list_runs(domain_id, workspace_id, filter=filter, started_after=started_after, started_before=started_before, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->list_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->list_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **started_after** | **date**|  | [optional] 
 **started_before** | **date**|  | [optional] 
 **sort** | [**LinkRunSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkRunListResponse**](LinkRunListResponse.md)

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

# **list_suggestions**
> LinkSuggestionListResponse list_suggestions(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)

List Suggestions

Return one filtered page of the domain's generated link suggestions.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_sort_order import LinkRuleSortOrder
from flowhunt.models.link_suggestion_list_response import LinkSuggestionListResponse
from flowhunt.models.link_suggestion_sort import LinkSuggestionSort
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    rule_id = 'rule_id_example' # str |  (optional)
    sort = flowhunt.LinkSuggestionSort() # LinkSuggestionSort |  (optional)
    sort_order = flowhunt.LinkRuleSortOrder() # LinkRuleSortOrder |  (optional)
    page = 1 # int |  (optional) (default to 1)
    page_size = 50 # int |  (optional) (default to 50)

    try:
        # List Suggestions
        api_response = api_instance.list_suggestions(domain_id, workspace_id, filter=filter, rule_id=rule_id, sort=sort, sort_order=sort_order, page=page, page_size=page_size)
        print("The response of AmICitedLinkBuildingApi->list_suggestions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->list_suggestions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **rule_id** | **str**|  | [optional] 
 **sort** | [**LinkSuggestionSort**](.md)|  | [optional] 
 **sort_order** | [**LinkRuleSortOrder**](.md)|  | [optional] 
 **page** | **int**|  | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 50]

### Return type

[**LinkSuggestionListResponse**](LinkSuggestionListResponse.md)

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

# **pause_rule**
> LinkRuleSchema pause_rule(domain_id, rule_id, workspace_id)

Pause Rule

Take one rule out of the next apply run.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_schema import LinkRuleSchema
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    rule_id = 'rule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Pause Rule
        api_response = api_instance.pause_rule(domain_id, rule_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->pause_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->pause_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **rule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkRuleSchema**](LinkRuleSchema.md)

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

# **preview_url**
> LinkPreviewResponse preview_url(domain_id, url, workspace_id)

Preview Url

Return what the domain's rules would write on one page, without writing it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_preview_response import LinkPreviewResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    url = 'url_example' # str | A page of this domain to read now
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Preview Url
        api_response = api_instance.preview_url(domain_id, url, workspace_id)
        print("The response of AmICitedLinkBuildingApi->preview_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->preview_url: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **url** | **str**| A page of this domain to read now | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkPreviewResponse**](LinkPreviewResponse.md)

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

# **refresh_page_suggestions**
> LinkPageRefreshResponse refresh_page_suggestions(domain_id, workspace_id, link_page_refresh_request)

Refresh Page Suggestions

Queue one explicit page-scoped suggestion regeneration.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_page_refresh_request import LinkPageRefreshRequest
from flowhunt.models.link_page_refresh_response import LinkPageRefreshResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_page_refresh_request = flowhunt.LinkPageRefreshRequest() # LinkPageRefreshRequest | 

    try:
        # Refresh Page Suggestions
        api_response = api_instance.refresh_page_suggestions(domain_id, workspace_id, link_page_refresh_request)
        print("The response of AmICitedLinkBuildingApi->refresh_page_suggestions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->refresh_page_suggestions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_page_refresh_request** | [**LinkPageRefreshRequest**](LinkPageRefreshRequest.md)|  | 

### Return type

[**LinkPageRefreshResponse**](LinkPageRefreshResponse.md)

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

# **remove_all**
> Completed remove_all(domain_id, workspace_id)

Remove All

Queue a run that strips every link the module wrote.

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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Remove All
        api_response = api_instance.remove_all(domain_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->remove_all:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->remove_all: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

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

# **resume_rule**
> LinkRuleSchema resume_rule(domain_id, rule_id, workspace_id)

Resume Rule

Put one rule back into the next apply run.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_schema import LinkRuleSchema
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    rule_id = 'rule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Resume Rule
        api_response = api_instance.resume_rule(domain_id, rule_id, workspace_id)
        print("The response of AmICitedLinkBuildingApi->resume_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->resume_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **rule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkRuleSchema**](LinkRuleSchema.md)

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

# **set_rules_locale_bulk**
> LinkRuleBulkResultResponse set_rules_locale_bulk(domain_id, workspace_id, link_rule_bulk_locale_request)

Set Rules Locale Bulk

Change the locale on many rules at once, by id or by filter; a null
locale means any language.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_bulk_locale_request import LinkRuleBulkLocaleRequest
from flowhunt.models.link_rule_bulk_result_response import LinkRuleBulkResultResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_rule_bulk_locale_request = flowhunt.LinkRuleBulkLocaleRequest() # LinkRuleBulkLocaleRequest | 

    try:
        # Set Rules Locale Bulk
        api_response = api_instance.set_rules_locale_bulk(domain_id, workspace_id, link_rule_bulk_locale_request)
        print("The response of AmICitedLinkBuildingApi->set_rules_locale_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->set_rules_locale_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_rule_bulk_locale_request** | [**LinkRuleBulkLocaleRequest**](LinkRuleBulkLocaleRequest.md)|  | 

### Return type

[**LinkRuleBulkResultResponse**](LinkRuleBulkResultResponse.md)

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

# **set_rules_priority_bulk**
> LinkRuleBulkResultResponse set_rules_priority_bulk(domain_id, workspace_id, link_rule_bulk_priority_request)

Set Rules Priority Bulk

Change the priority on many rules at once, by id or by filter.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_bulk_priority_request import LinkRuleBulkPriorityRequest
from flowhunt.models.link_rule_bulk_result_response import LinkRuleBulkResultResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_rule_bulk_priority_request = flowhunt.LinkRuleBulkPriorityRequest() # LinkRuleBulkPriorityRequest | 

    try:
        # Set Rules Priority Bulk
        api_response = api_instance.set_rules_priority_bulk(domain_id, workspace_id, link_rule_bulk_priority_request)
        print("The response of AmICitedLinkBuildingApi->set_rules_priority_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->set_rules_priority_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_rule_bulk_priority_request** | [**LinkRuleBulkPriorityRequest**](LinkRuleBulkPriorityRequest.md)|  | 

### Return type

[**LinkRuleBulkResultResponse**](LinkRuleBulkResultResponse.md)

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

# **set_rules_status_bulk**
> LinkRuleBulkResultResponse set_rules_status_bulk(domain_id, workspace_id, link_rule_bulk_status_request)

Set Rules Status Bulk

Pause or resume many rules at once, by id or by filter.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_bulk_result_response import LinkRuleBulkResultResponse
from flowhunt.models.link_rule_bulk_status_request import LinkRuleBulkStatusRequest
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_rule_bulk_status_request = flowhunt.LinkRuleBulkStatusRequest() # LinkRuleBulkStatusRequest | 

    try:
        # Set Rules Status Bulk
        api_response = api_instance.set_rules_status_bulk(domain_id, workspace_id, link_rule_bulk_status_request)
        print("The response of AmICitedLinkBuildingApi->set_rules_status_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->set_rules_status_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_rule_bulk_status_request** | [**LinkRuleBulkStatusRequest**](LinkRuleBulkStatusRequest.md)|  | 

### Return type

[**LinkRuleBulkResultResponse**](LinkRuleBulkResultResponse.md)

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

# **set_suggestions_enabled_bulk**
> LinkSuggestionBulkResultResponse set_suggestions_enabled_bulk(domain_id, workspace_id, link_suggestion_bulk_enabled_request)

Set Suggestions Enabled Bulk

Enable or disable many suggestions at once, by id or by filter (POST so
the id list or filter travels in the body).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_suggestion_bulk_enabled_request import LinkSuggestionBulkEnabledRequest
from flowhunt.models.link_suggestion_bulk_result_response import LinkSuggestionBulkResultResponse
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_suggestion_bulk_enabled_request = flowhunt.LinkSuggestionBulkEnabledRequest() # LinkSuggestionBulkEnabledRequest | 

    try:
        # Set Suggestions Enabled Bulk
        api_response = api_instance.set_suggestions_enabled_bulk(domain_id, workspace_id, link_suggestion_bulk_enabled_request)
        print("The response of AmICitedLinkBuildingApi->set_suggestions_enabled_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->set_suggestions_enabled_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_suggestion_bulk_enabled_request** | [**LinkSuggestionBulkEnabledRequest**](LinkSuggestionBulkEnabledRequest.md)|  | 

### Return type

[**LinkSuggestionBulkResultResponse**](LinkSuggestionBulkResultResponse.md)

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

# **update_rule**
> LinkRuleSchema update_rule(domain_id, rule_id, workspace_id, link_rule_update_request)

Update Rule

Change one rule's editable fields.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_rule_schema import LinkRuleSchema
from flowhunt.models.link_rule_update_request import LinkRuleUpdateRequest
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    rule_id = 'rule_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_rule_update_request = flowhunt.LinkRuleUpdateRequest() # LinkRuleUpdateRequest | 

    try:
        # Update Rule
        api_response = api_instance.update_rule(domain_id, rule_id, workspace_id, link_rule_update_request)
        print("The response of AmICitedLinkBuildingApi->update_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->update_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **rule_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_rule_update_request** | [**LinkRuleUpdateRequest**](LinkRuleUpdateRequest.md)|  | 

### Return type

[**LinkRuleSchema**](LinkRuleSchema.md)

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

# **update_settings**
> LinkBuildingSettingsResponse update_settings(domain_id, workspace_id, link_building_settings_update_request)

Update Settings

Turn link building on or off and change the density policy.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_building_settings_response import LinkBuildingSettingsResponse
from flowhunt.models.link_building_settings_update_request import LinkBuildingSettingsUpdateRequest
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
    api_instance = flowhunt.AmICitedLinkBuildingApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_building_settings_update_request = flowhunt.LinkBuildingSettingsUpdateRequest() # LinkBuildingSettingsUpdateRequest | 

    try:
        # Update Settings
        api_response = api_instance.update_settings(domain_id, workspace_id, link_building_settings_update_request)
        print("The response of AmICitedLinkBuildingApi->update_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkBuildingApi->update_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_building_settings_update_request** | [**LinkBuildingSettingsUpdateRequest**](LinkBuildingSettingsUpdateRequest.md)|  | 

### Return type

[**LinkBuildingSettingsResponse**](LinkBuildingSettingsResponse.md)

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

