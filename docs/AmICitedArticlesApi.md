# flowhunt.AmICitedArticlesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_amicited_article**](AmICitedArticlesApi.md#delete_amicited_article) | **DELETE** /v2/amicited/articles/{article_id} | Delete Amicited Article
[**export_amicited_article**](AmICitedArticlesApi.md#export_amicited_article) | **GET** /v2/amicited/articles/{article_id}/export | Export Amicited Article
[**generate_amicited_article**](AmICitedArticlesApi.md#generate_amicited_article) | **POST** /v2/amicited/articles/generate | Generate Amicited Article
[**get_amicited_article**](AmICitedArticlesApi.md#get_amicited_article) | **GET** /v2/amicited/articles/{article_id} | Get Amicited Article
[**list_amicited_article_prompts**](AmICitedArticlesApi.md#list_amicited_article_prompts) | **GET** /v2/amicited/articles/{article_id}/prompts | List Amicited Article Prompts
[**list_amicited_articles**](AmICitedArticlesApi.md#list_amicited_articles) | **GET** /v2/amicited/articles | List Amicited Articles
[**retry_amicited_article**](AmICitedArticlesApi.md#retry_amicited_article) | **POST** /v2/amicited/articles/{article_id}/retry | Retry Amicited Article
[**set_amicited_article_public_share**](AmICitedArticlesApi.md#set_amicited_article_public_share) | **PATCH** /v2/amicited/articles/{article_id}/public-share | Set Amicited Article Public Share
[**update_amicited_article**](AmICitedArticlesApi.md#update_amicited_article) | **PATCH** /v2/amicited/articles/{article_id} | Update Amicited Article


# **delete_amicited_article**
> Completed delete_amicited_article(article_id, workspace_id, domain_id)

Delete Amicited Article

Delete an AmICited article.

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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Delete Amicited Article
        api_response = api_instance.delete_amicited_article(article_id, workspace_id, domain_id)
        print("The response of AmICitedArticlesApi->delete_amicited_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->delete_amicited_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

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

# **export_amicited_article**
> export_amicited_article(article_id, workspace_id, domain_id, format)

Export Amicited Article

Download the article rendered as Markdown, HTML, PDF, or DOCX.

The rendered bytes are returned in full (already materialized in memory)
with an ``attachment`` ``Content-Disposition`` so browsers save the file.
Non-ASCII filenames use RFC 5987 ``filename*``; the ASCII ``filename``
fallback for older clients keeps the extension and degrades to
``article.<ext>`` when the title transliterates to nothing.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.article_export_format import ArticleExportFormat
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    format = flowhunt.ArticleExportFormat() # ArticleExportFormat | Export format: markdown, html, pdf, or doc

    try:
        # Export Amicited Article
        api_instance.export_amicited_article(article_id, workspace_id, domain_id, format)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->export_amicited_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **format** | [**ArticleExportFormat**](.md)| Export format: markdown, html, pdf, or doc | 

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
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generate_amicited_article**
> AmICitedArticleResponse generate_amicited_article(workspace_id, am_i_cited_article_generate_request)

Generate Amicited Article

Generate an AmICited article from a domain's tracked prompts.

Persists the article in the ``generating`` status with a snapshot of the
generation settings and enqueues the background generation task; the draft
body is filled in asynchronously, so the record is returned immediately and
is queryable via ``GET`` while it drafts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_generate_request import AmICitedArticleGenerateRequest
from flowhunt.models.am_i_cited_article_response import AmICitedArticleResponse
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    am_i_cited_article_generate_request = flowhunt.AmICitedArticleGenerateRequest() # AmICitedArticleGenerateRequest | 

    try:
        # Generate Amicited Article
        api_response = api_instance.generate_amicited_article(workspace_id, am_i_cited_article_generate_request)
        print("The response of AmICitedArticlesApi->generate_amicited_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->generate_amicited_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **am_i_cited_article_generate_request** | [**AmICitedArticleGenerateRequest**](AmICitedArticleGenerateRequest.md)|  | 

### Return type

[**AmICitedArticleResponse**](AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_amicited_article**
> AmICitedArticleResponse get_amicited_article(article_id, workspace_id, domain_id)

Get Amicited Article

Get a single AmICited article by ID, including its Markdown body.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_response import AmICitedArticleResponse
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Amicited Article
        api_response = api_instance.get_amicited_article(article_id, workspace_id, domain_id)
        print("The response of AmICitedArticlesApi->get_amicited_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->get_amicited_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**AmICitedArticleResponse**](AmICitedArticleResponse.md)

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

# **list_amicited_article_prompts**
> AmICitedArticlePromptsResponse list_amicited_article_prompts(article_id, workspace_id, domain_id)

List Amicited Article Prompts

Return the tracked prompts an article was generated from (issue #6738).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_prompts_response import AmICitedArticlePromptsResponse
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # List Amicited Article Prompts
        api_response = api_instance.list_amicited_article_prompts(article_id, workspace_id, domain_id)
        print("The response of AmICitedArticlesApi->list_amicited_article_prompts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->list_amicited_article_prompts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**AmICitedArticlePromptsResponse**](AmICitedArticlePromptsResponse.md)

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

# **list_amicited_articles**
> AmICitedArticleListResponse list_amicited_articles(workspace_id, domain_id, tag_id=tag_id, search=search, limit=limit, offset=offset)

List Amicited Articles

List the workspace's AmICited articles for a domain.

The response also carries ``monthly_count`` — the number of articles created
this month in the workspace — for the dashboard's usage indicator.
Pass ``tag_id`` to filter by a single workspace tag (category), and
``search`` to match words in the title.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_list_response import AmICitedArticleListResponse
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain ID
    tag_id = 'tag_id_example' # str | Optional tag filter (optional)
    search = 'search_example' # str | Case-insensitive substring of the title (optional)
    limit = 50 # int |  (optional) (default to 50)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List Amicited Articles
        api_response = api_instance.list_amicited_articles(workspace_id, domain_id, tag_id=tag_id, search=search, limit=limit, offset=offset)
        print("The response of AmICitedArticlesApi->list_amicited_articles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->list_amicited_articles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain ID | 
 **tag_id** | **str**| Optional tag filter | [optional] 
 **search** | **str**| Case-insensitive substring of the title | [optional] 
 **limit** | **int**|  | [optional] [default to 50]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**AmICitedArticleListResponse**](AmICitedArticleListResponse.md)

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

# **retry_amicited_article**
> AmICitedArticleResponse retry_amicited_article(article_id, workspace_id, domain_id)

Retry Amicited Article

Reset a failed article to ``generating`` and re-enqueue generation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_response import AmICitedArticleResponse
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Retry Amicited Article
        api_response = api_instance.retry_amicited_article(article_id, workspace_id, domain_id)
        print("The response of AmICitedArticlesApi->retry_amicited_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->retry_amicited_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**AmICitedArticleResponse**](AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_amicited_article_public_share**
> AmICitedArticleResponse set_amicited_article_public_share(article_id, workspace_id, domain_id, am_i_cited_article_public_share_request)

Set Amicited Article Public Share

Grant or revoke public-share consent for an article.

On grant, an unguessable ``public_share_id`` is minted (if not already
set) so the article is publicly readable at the public URL. On revoke,
the token is cleared and the public URL immediately stops resolving.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_public_share_request import AmICitedArticlePublicShareRequest
from flowhunt.models.am_i_cited_article_response import AmICitedArticleResponse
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    am_i_cited_article_public_share_request = flowhunt.AmICitedArticlePublicShareRequest() # AmICitedArticlePublicShareRequest | 

    try:
        # Set Amicited Article Public Share
        api_response = api_instance.set_amicited_article_public_share(article_id, workspace_id, domain_id, am_i_cited_article_public_share_request)
        print("The response of AmICitedArticlesApi->set_amicited_article_public_share:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->set_amicited_article_public_share: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **am_i_cited_article_public_share_request** | [**AmICitedArticlePublicShareRequest**](AmICitedArticlePublicShareRequest.md)|  | 

### Return type

[**AmICitedArticleResponse**](AmICitedArticleResponse.md)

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

# **update_amicited_article**
> AmICitedArticleResponse update_amicited_article(article_id, workspace_id, domain_id, am_i_cited_article_update_request)

Update Amicited Article

Apply an editor save to an AmICited article.

Only the provided fields (title / Markdown body / SEO meta / lifecycle
status) are changed; the body is written to S3 server-side.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_article_response import AmICitedArticleResponse
from flowhunt.models.am_i_cited_article_update_request import AmICitedArticleUpdateRequest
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
    api_instance = flowhunt.AmICitedArticlesApi(api_client)
    article_id = 'article_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    am_i_cited_article_update_request = flowhunt.AmICitedArticleUpdateRequest() # AmICitedArticleUpdateRequest | 

    try:
        # Update Amicited Article
        api_response = api_instance.update_amicited_article(article_id, workspace_id, domain_id, am_i_cited_article_update_request)
        print("The response of AmICitedArticlesApi->update_amicited_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedArticlesApi->update_amicited_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **am_i_cited_article_update_request** | [**AmICitedArticleUpdateRequest**](AmICitedArticleUpdateRequest.md)|  | 

### Return type

[**AmICitedArticleResponse**](AmICitedArticleResponse.md)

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

