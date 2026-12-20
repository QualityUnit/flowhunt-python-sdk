# flowhunt.AmICitedIssuesApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_issues**](AmICitedIssuesApi.md#list_issues) | **GET** /v2/amicited/issues | List Issues
[**set_issue_status**](AmICitedIssuesApi.md#set_issue_status) | **PATCH** /v2/amicited/issues/{issue_id} | Set Issue Status
[**start_issue_scan**](AmICitedIssuesApi.md#start_issue_scan) | **POST** /v2/amicited/issues/scan | Start Issue Scan
[**turn_on_weekly_agent**](AmICitedIssuesApi.md#turn_on_weekly_agent) | **POST** /v2/amicited/issues/weekly-agent | Turn On Weekly Agent


# **list_issues**
> AmICitedIssuesResponse list_issues(workspace_id, domain_id)

List Issues

Return one AmICited domain's issues, sorted for display.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_issues_response import AmICitedIssuesResponse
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
    api_instance = flowhunt.AmICitedIssuesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Domain scope

    try:
        # List Issues
        api_response = api_instance.list_issues(workspace_id, domain_id)
        print("The response of AmICitedIssuesApi->list_issues:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedIssuesApi->list_issues: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Domain scope | 

### Return type

[**AmICitedIssuesResponse**](AmICitedIssuesResponse.md)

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

# **set_issue_status**
> AmICitedIssueResponse set_issue_status(issue_id, workspace_id, am_i_cited_issue_status_request)

Set Issue Status

Mark one issue open, done or dismissed, and link the chat working on it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_issue_response import AmICitedIssueResponse
from flowhunt.models.am_i_cited_issue_status_request import AmICitedIssueStatusRequest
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
    api_instance = flowhunt.AmICitedIssuesApi(api_client)
    issue_id = 'issue_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_issue_status_request = flowhunt.AmICitedIssueStatusRequest() # AmICitedIssueStatusRequest | 

    try:
        # Set Issue Status
        api_response = api_instance.set_issue_status(issue_id, workspace_id, am_i_cited_issue_status_request)
        print("The response of AmICitedIssuesApi->set_issue_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedIssuesApi->set_issue_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **issue_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_issue_status_request** | [**AmICitedIssueStatusRequest**](AmICitedIssueStatusRequest.md)|  | 

### Return type

[**AmICitedIssueResponse**](AmICitedIssueResponse.md)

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

# **start_issue_scan**
> AmICitedIssueScanResponse start_issue_scan(workspace_id, am_i_cited_issue_scan_request)

Start Issue Scan

Start the first scan of a domain, or return the one already running.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_issue_scan_request import AmICitedIssueScanRequest
from flowhunt.models.am_i_cited_issue_scan_response import AmICitedIssueScanResponse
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
    api_instance = flowhunt.AmICitedIssuesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_issue_scan_request = flowhunt.AmICitedIssueScanRequest() # AmICitedIssueScanRequest | 

    try:
        # Start Issue Scan
        api_response = api_instance.start_issue_scan(workspace_id, am_i_cited_issue_scan_request)
        print("The response of AmICitedIssuesApi->start_issue_scan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedIssuesApi->start_issue_scan: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_issue_scan_request** | [**AmICitedIssueScanRequest**](AmICitedIssueScanRequest.md)|  | 

### Return type

[**AmICitedIssueScanResponse**](AmICitedIssueScanResponse.md)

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

# **turn_on_weekly_agent**
> AmICitedWeeklyAgentResponse turn_on_weekly_agent(workspace_id, am_i_cited_issue_weekly_agent_request)

Turn On Weekly Agent

Create the domain's weekly content-plan agent, or return the existing one.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_issue_weekly_agent_request import AmICitedIssueWeeklyAgentRequest
from flowhunt.models.am_i_cited_weekly_agent_response import AmICitedWeeklyAgentResponse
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
    api_instance = flowhunt.AmICitedIssuesApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    am_i_cited_issue_weekly_agent_request = flowhunt.AmICitedIssueWeeklyAgentRequest() # AmICitedIssueWeeklyAgentRequest | 

    try:
        # Turn On Weekly Agent
        api_response = api_instance.turn_on_weekly_agent(workspace_id, am_i_cited_issue_weekly_agent_request)
        print("The response of AmICitedIssuesApi->turn_on_weekly_agent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedIssuesApi->turn_on_weekly_agent: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **am_i_cited_issue_weekly_agent_request** | [**AmICitedIssueWeeklyAgentRequest**](AmICitedIssueWeeklyAgentRequest.md)|  | 

### Return type

[**AmICitedWeeklyAgentResponse**](AmICitedWeeklyAgentResponse.md)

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

