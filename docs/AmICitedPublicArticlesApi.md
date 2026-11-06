# flowhunt.AmICitedPublicArticlesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_amicited_public_article**](AmICitedPublicArticlesApi.md#get_amicited_public_article) | **GET** /v2/amicited/public-articles/{public_share_id} | Get Amicited Public Article


# **get_amicited_public_article**
> AmICitedPublicArticleResponse get_amicited_public_article(public_share_id, format=format)

Get Amicited Public Article

Public, unauthenticated read of a shared article.

The opaque ``public_share_id`` is the sole trust boundary. If it does
not match a shared article, the response is a ``302`` to the FlowHunt
marketing site (per the spec on issue #6584). With ``?format=markdown``
the response is the raw Markdown body as ``text/markdown``; otherwise a
JSON view is returned.

### Example


```python
import flowhunt
from flowhunt.models.am_i_cited_public_article_response import AmICitedPublicArticleResponse
from flowhunt.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.flowhunt.io
# See configuration.py for a list of all supported configuration parameters.
configuration = flowhunt.Configuration(
    host = "https://api.flowhunt.io"
)


# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.AmICitedPublicArticlesApi(api_client)
    public_share_id = 'public_share_id_example' # str | 
    format = '' # str | Optional response format — 'markdown' returns the raw Markdown body as text/markdown; 'html' returns the rendered, sanitized body as a text/html fragment; otherwise JSON is returned. (optional) (default to '')

    try:
        # Get Amicited Public Article
        api_response = api_instance.get_amicited_public_article(public_share_id, format=format)
        print("The response of AmICitedPublicArticlesApi->get_amicited_public_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedPublicArticlesApi->get_amicited_public_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **public_share_id** | **str**|  | 
 **format** | **str**| Optional response format — &#39;markdown&#39; returns the raw Markdown body as text/markdown; &#39;html&#39; returns the rendered, sanitized body as a text/html fragment; otherwise JSON is returned. | [optional] [default to &#39;&#39;]

### Return type

[**AmICitedPublicArticleResponse**](AmICitedPublicArticleResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/markdown, text/html

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**302** | Article is not publicly shared |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

