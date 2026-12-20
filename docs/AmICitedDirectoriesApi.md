# flowhunt.AmICitedDirectoriesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_directory_tree**](AmICitedDirectoriesApi.md#get_directory_tree) | **GET** /v2/amicited/directories | Get Directory Tree


# **get_directory_tree**
> AmICitedDirectoryTreeResponse get_directory_tree(start_date, end_date, workspace_id, domain_id, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, directory=directory, depth=depth, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)

Get Directory Tree

Return one level of the site's directory tree, across every search engine.

One level per call rather than the whole tree: a client asks for the root,
then for the children of whatever the user opened, and each row's
``has_children`` says whether opening it will return anything. A subtree read
is a range scan over that subtree's clustered directory prefix, so expanding
a deep node costs what that node holds rather than what the site does.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_directory_tree_response import AmICitedDirectoryTreeResponse
from flowhunt.models.app_domain_amicited_keyword_warehouse_models_sort_order import AppDomainAmicitedKeywordWarehouseModelsSortOrder
from flowhunt.models.directory_tree_sort import DirectoryTreeSort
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
    api_instance = flowhunt.AmICitedDirectoriesApi(api_client)
    start_date = '2013-10-20' # date | First day of the window
    end_date = '2013-10-20' # date | Last day of the window, inclusive
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    filter = ['filter_example'] # List[str] |  (optional)
    comparison_start_date = '2013-10-20' # date | First day of the comparison window (optional)
    comparison_end_date = '2013-10-20' # date | Last day of the comparison window, inclusive (optional)
    directory = '/' # str |  (optional) (default to '/')
    depth = 56 # int |  (optional)
    sort_by = flowhunt.DirectoryTreeSort() # DirectoryTreeSort |  (optional)
    sort_order = flowhunt.AppDomainAmicitedKeywordWarehouseModelsSortOrder() # AppDomainAmicitedKeywordWarehouseModelsSortOrder |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # Get Directory Tree
        api_response = api_instance.get_directory_tree(start_date, end_date, workspace_id, domain_id, filter=filter, comparison_start_date=comparison_start_date, comparison_end_date=comparison_end_date, directory=directory, depth=depth, sort_by=sort_by, sort_order=sort_order, offset=offset, limit=limit)
        print("The response of AmICitedDirectoriesApi->get_directory_tree:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedDirectoriesApi->get_directory_tree: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| First day of the window | 
 **end_date** | **date**| Last day of the window, inclusive | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **filter** | [**List[str]**](str.md)|  | [optional] 
 **comparison_start_date** | **date**| First day of the comparison window | [optional] 
 **comparison_end_date** | **date**| Last day of the comparison window, inclusive | [optional] 
 **directory** | **str**|  | [optional] [default to &#39;/&#39;]
 **depth** | **int**|  | [optional] 
 **sort_by** | [**DirectoryTreeSort**](.md)|  | [optional] 
 **sort_order** | [**AppDomainAmicitedKeywordWarehouseModelsSortOrder**](.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**AmICitedDirectoryTreeResponse**](AmICitedDirectoryTreeResponse.md)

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

