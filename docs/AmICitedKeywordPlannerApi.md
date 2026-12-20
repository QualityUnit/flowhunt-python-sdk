# flowhunt.AmICitedKeywordPlannerApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**discover_keyword_ideas**](AmICitedKeywordPlannerApi.md#discover_keyword_ideas) | **POST** /v2/amicited/keyword-planner/ideas | Discover Keyword Ideas
[**get_keyword_planner_demand**](AmICitedKeywordPlannerApi.md#get_keyword_planner_demand) | **POST** /v2/amicited/keyword-planner/demand | Get Keyword Planner Demand
[**get_keyword_planner_status**](AmICitedKeywordPlannerApi.md#get_keyword_planner_status) | **GET** /v2/amicited/keyword-planner/status | Get Keyword Planner Status
[**get_prompt_keyword_research**](AmICitedKeywordPlannerApi.md#get_prompt_keyword_research) | **GET** /v2/amicited/keyword-planner/prompt-research | Get Prompt Keyword Research
[**research_prompt_keywords**](AmICitedKeywordPlannerApi.md#research_prompt_keywords) | **POST** /v2/amicited/keyword-planner/prompt-research | Research Prompt Keywords


# **discover_keyword_ideas**
> KeywordIdeasPage discover_keyword_ideas(keyword_ideas_request)

Discover Keyword Ideas

Return keyword ideas from seed keywords, a landing page, or both.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.keyword_ideas_page import KeywordIdeasPage
from flowhunt.models.keyword_ideas_request import KeywordIdeasRequest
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
    api_instance = flowhunt.AmICitedKeywordPlannerApi(api_client)
    keyword_ideas_request = flowhunt.KeywordIdeasRequest() # KeywordIdeasRequest | 

    try:
        # Discover Keyword Ideas
        api_response = api_instance.discover_keyword_ideas(keyword_ideas_request)
        print("The response of AmICitedKeywordPlannerApi->discover_keyword_ideas:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordPlannerApi->discover_keyword_ideas: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword_ideas_request** | [**KeywordIdeasRequest**](KeywordIdeasRequest.md)|  | 

### Return type

[**KeywordIdeasPage**](KeywordIdeasPage.md)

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

# **get_keyword_planner_demand**
> QueryDemandResult get_keyword_planner_demand(query_demand_request)

Get Keyword Planner Demand

Return Planner search demand for selected queries.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.query_demand_request import QueryDemandRequest
from flowhunt.models.query_demand_result import QueryDemandResult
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
    api_instance = flowhunt.AmICitedKeywordPlannerApi(api_client)
    query_demand_request = flowhunt.QueryDemandRequest() # QueryDemandRequest | 

    try:
        # Get Keyword Planner Demand
        api_response = api_instance.get_keyword_planner_demand(query_demand_request)
        print("The response of AmICitedKeywordPlannerApi->get_keyword_planner_demand:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordPlannerApi->get_keyword_planner_demand: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query_demand_request** | [**QueryDemandRequest**](QueryDemandRequest.md)|  | 

### Return type

[**QueryDemandResult**](QueryDemandResult.md)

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

# **get_keyword_planner_status**
> PlannerStatus get_keyword_planner_status(workspace_id, domain_id)

Get Keyword Planner Status

Return whether the domain can use Keyword Planner, and today's usage.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.planner_status import PlannerStatus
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
    api_instance = flowhunt.AmICitedKeywordPlannerApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 

    try:
        # Get Keyword Planner Status
        api_response = api_instance.get_keyword_planner_status(workspace_id, domain_id)
        print("The response of AmICitedKeywordPlannerApi->get_keyword_planner_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordPlannerApi->get_keyword_planner_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 

### Return type

[**PlannerStatus**](PlannerStatus.md)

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

# **get_prompt_keyword_research**
> PromptKeywordResearchView get_prompt_keyword_research(workspace_id, domain_id, prompt_id)

Get Prompt Keyword Research

Return a prompt's stored Keyword Planner research, without calling Google.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_keyword_research_view import PromptKeywordResearchView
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
    api_instance = flowhunt.AmICitedKeywordPlannerApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    domain_id = 'domain_id_example' # str | 
    prompt_id = 'prompt_id_example' # str | 

    try:
        # Get Prompt Keyword Research
        api_response = api_instance.get_prompt_keyword_research(workspace_id, domain_id, prompt_id)
        print("The response of AmICitedKeywordPlannerApi->get_prompt_keyword_research:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordPlannerApi->get_prompt_keyword_research: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **domain_id** | **str**|  | 
 **prompt_id** | **str**|  | 

### Return type

[**PromptKeywordResearchView**](PromptKeywordResearchView.md)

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

# **research_prompt_keywords**
> PromptKeywordResearchView research_prompt_keywords(prompt_keyword_research_query)

Research Prompt Keywords

Research a prompt's keywords unless it was researched in the last 180 days.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.prompt_keyword_research_query import PromptKeywordResearchQuery
from flowhunt.models.prompt_keyword_research_view import PromptKeywordResearchView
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
    api_instance = flowhunt.AmICitedKeywordPlannerApi(api_client)
    prompt_keyword_research_query = flowhunt.PromptKeywordResearchQuery() # PromptKeywordResearchQuery | 

    try:
        # Research Prompt Keywords
        api_response = api_instance.research_prompt_keywords(prompt_keyword_research_query)
        print("The response of AmICitedKeywordPlannerApi->research_prompt_keywords:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedKeywordPlannerApi->research_prompt_keywords: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **prompt_keyword_research_query** | [**PromptKeywordResearchQuery**](PromptKeywordResearchQuery.md)|  | 

### Return type

[**PromptKeywordResearchView**](PromptKeywordResearchView.md)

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

