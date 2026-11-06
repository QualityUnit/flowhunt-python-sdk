# flowhunt.AmICitedSentimentApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_sentiment**](AmICitedSentimentApi.md#get_sentiment) | **GET** /v2/amicited/analytics/sentiment | Get Sentiment
[**get_sentiment_answer**](AmICitedSentimentApi.md#get_sentiment_answer) | **GET** /v2/amicited/analytics/sentiment/answer | Get Sentiment Answer
[**get_sentiment_mentions**](AmICitedSentimentApi.md#get_sentiment_mentions) | **GET** /v2/amicited/analytics/sentiment/mentions | Get Sentiment Mentions


# **get_sentiment**
> AmICitedSentimentResponse get_sentiment(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id)

Get Sentiment

The Sentiment report: how favourably AI answers treat the domain's brand
against the other brands they name, with share of voice beside sentiment per
brand, the daily trend and the split by AI engine.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_sentiment_response import AmICitedSentimentResponse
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
    api_instance = flowhunt.AmICitedSentimentApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to report on
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Restrict every figure to one AI engine (e.g. 'chatgpt', 'google_ai_overview'). Omit for all engines. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. (optional)

    try:
        # Get Sentiment
        api_response = api_instance.get_sentiment(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id)
        print("The response of AmICitedSentimentApi->get_sentiment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSentimentApi->get_sentiment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to report on | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Restrict every figure to one AI engine (e.g. &#39;chatgpt&#39;, &#39;google_ai_overview&#39;). Omit for all engines. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | [optional] 

### Return type

[**AmICitedSentimentResponse**](AmICitedSentimentResponse.md)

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

# **get_sentiment_answer**
> AmICitedSentimentAnswerResponse get_sentiment_answer(workspace_id, domain_id, response_id, days=days, start_date=start_date, end_date=end_date)

Get Sentiment Answer

One AI answer in full, with every brand it named and each one's score.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_sentiment_answer_response import AmICitedSentimentAnswerResponse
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
    api_instance = flowhunt.AmICitedSentimentApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to report on
    response_id = 'response_id_example' # str | The answer a mention row points at.
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)

    try:
        # Get Sentiment Answer
        api_response = api_instance.get_sentiment_answer(workspace_id, domain_id, response_id, days=days, start_date=start_date, end_date=end_date)
        print("The response of AmICitedSentimentApi->get_sentiment_answer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSentimentApi->get_sentiment_answer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to report on | 
 **response_id** | **str**| The answer a mention row points at. | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 

### Return type

[**AmICitedSentimentAnswerResponse**](AmICitedSentimentAnswerResponse.md)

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

# **get_sentiment_mentions**
> AmICitedSentimentMentionsResponse get_sentiment_mentions(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, brand=brand, limit=limit, offset=offset)

Get Sentiment Mentions

The scored brand mentions, lowest score first, each with the sentence of
the answer that named the brand.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_sentiment_mentions_response import AmICitedSentimentMentionsResponse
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
    api_instance = flowhunt.AmICitedSentimentApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain to report on
    days = 30 # int | Window size ending today (UTC). (optional) (default to 30)
    start_date = '2013-10-20' # date | First day of a custom range (UTC). With end_date, overrides days. (optional)
    end_date = '2013-10-20' # date | Last day of a custom range, inclusive (UTC). (optional)
    provider = 'provider_example' # str | Restrict every figure to one AI engine (e.g. 'chatgpt', 'google_ai_overview'). Omit for all engines. (optional)
    country = 'country_example' # str | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries. (optional)
    tag_id = 'tag_id_example' # str | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. (optional)
    brand = 'brand_example' # str | One brand's normalized key, as the report's brand rows carry it. Omit for every brand. (optional)
    limit = 25 # int | Rows per page. (optional) (default to 25)
    offset = 0 # int | Rows to skip. (optional) (default to 0)

    try:
        # Get Sentiment Mentions
        api_response = api_instance.get_sentiment_mentions(workspace_id, domain_id, days=days, start_date=start_date, end_date=end_date, provider=provider, country=country, tag_id=tag_id, brand=brand, limit=limit, offset=offset)
        print("The response of AmICitedSentimentApi->get_sentiment_mentions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedSentimentApi->get_sentiment_mentions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain to report on | 
 **days** | **int**| Window size ending today (UTC). | [optional] [default to 30]
 **start_date** | **date**| First day of a custom range (UTC). With end_date, overrides days. | [optional] 
 **end_date** | **date**| Last day of a custom range, inclusive (UTC). | [optional] 
 **provider** | **str**| Restrict every figure to one AI engine (e.g. &#39;chatgpt&#39;, &#39;google_ai_overview&#39;). Omit for all engines. | [optional] 
 **country** | **str**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] 
 **tag_id** | **str**| Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | [optional] 
 **brand** | **str**| One brand&#39;s normalized key, as the report&#39;s brand rows carry it. Omit for every brand. | [optional] 
 **limit** | **int**| Rows per page. | [optional] [default to 25]
 **offset** | **int**| Rows to skip. | [optional] [default to 0]

### Return type

[**AmICitedSentimentMentionsResponse**](AmICitedSentimentMentionsResponse.md)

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

