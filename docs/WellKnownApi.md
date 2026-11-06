# flowhunt.WellKnownApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**aistudio_protected_resource_metadata**](WellKnownApi.md#aistudio_protected_resource_metadata) | **GET** /.well-known/oauth-protected-resource/mcp/aistudio | Aistudio Protected Resource Metadata
[**amicited_protected_resource_metadata**](WellKnownApi.md#amicited_protected_resource_metadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited/{workspace_id} | Amicited Protected Resource Metadata
[**amicited_shared_protected_resource_metadata**](WellKnownApi.md#amicited_shared_protected_resource_metadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited | Amicited Shared Protected Resource Metadata
[**marketing_protected_resource_metadata**](WellKnownApi.md#marketing_protected_resource_metadata) | **GET** /.well-known/oauth-protected-resource/mcp/marketing | Marketing Protected Resource Metadata
[**oauth_authorization_server_metadata**](WellKnownApi.md#oauth_authorization_server_metadata) | **GET** /.well-known/oauth-authorization-server | Oauth Authorization Server Metadata
[**openai_apps_challenge**](WellKnownApi.md#openai_apps_challenge) | **GET** /.well-known/openai-apps-challenge | Openai Apps Challenge
[**openid_configuration**](WellKnownApi.md#openid_configuration) | **GET** /.well-known/openid-configuration | Openid Configuration


# **aistudio_protected_resource_metadata**
> Dict[str, object] aistudio_protected_resource_metadata()

Aistudio Protected Resource Metadata

RFC 9728 metadata for the AI Studio MCP endpoint.

The resource names no workspace; the user picks one on the consent screen
and the token carries it.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)

    try:
        # Aistudio Protected Resource Metadata
        api_response = api_instance.aistudio_protected_resource_metadata()
        print("The response of WellKnownApi->aistudio_protected_resource_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->aistudio_protected_resource_metadata: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **amicited_protected_resource_metadata**
> Dict[str, object] amicited_protected_resource_metadata(workspace_id)

Amicited Protected Resource Metadata

RFC 9728 metadata for one workspace's AmICited MCP endpoint.

Built entirely from the path parameter with no repository call, so the
response is identical for a real and an imaginary workspace and cannot be
used to enumerate which ones exist.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Amicited Protected Resource Metadata
        api_response = api_instance.amicited_protected_resource_metadata(workspace_id)
        print("The response of WellKnownApi->amicited_protected_resource_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->amicited_protected_resource_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **amicited_shared_protected_resource_metadata**
> Dict[str, object] amicited_shared_protected_resource_metadata()

Amicited Shared Protected Resource Metadata

RFC 9728 metadata for the shared AmICited MCP endpoint.

The resource names no workspace; the user picks one on the consent screen
and the token carries it.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)

    try:
        # Amicited Shared Protected Resource Metadata
        api_response = api_instance.amicited_shared_protected_resource_metadata()
        print("The response of WellKnownApi->amicited_shared_protected_resource_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->amicited_shared_protected_resource_metadata: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **marketing_protected_resource_metadata**
> Dict[str, object] marketing_protected_resource_metadata()

Marketing Protected Resource Metadata

RFC 9728 metadata for the canonical Marketing MCP endpoint.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)

    try:
        # Marketing Protected Resource Metadata
        api_response = api_instance.marketing_protected_resource_metadata()
        print("The response of WellKnownApi->marketing_protected_resource_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->marketing_protected_resource_metadata: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauth_authorization_server_metadata**
> Dict[str, object] oauth_authorization_server_metadata()

Oauth Authorization Server Metadata

RFC 8414 metadata for FlowHunt's OAuth 2.1 authorization server.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)

    try:
        # Oauth Authorization Server Metadata
        api_response = api_instance.oauth_authorization_server_metadata()
        print("The response of WellKnownApi->oauth_authorization_server_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->oauth_authorization_server_metadata: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **openai_apps_challenge**
> str openai_apps_challenge()

Openai Apps Challenge

Return the configured OpenAI domain-verification challenge token.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)

    try:
        # Openai Apps Challenge
        api_response = api_instance.openai_apps_challenge()
        print("The response of WellKnownApi->openai_apps_challenge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->openai_apps_challenge: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **openid_configuration**
> Dict[str, object] openid_configuration()

Openid Configuration

The same document under its OpenID Connect Discovery name.

The MCP specification requires a server to publish at least one of the two
locations but requires *clients* to support both, and real clients differ
in which they try first. Serving one document from both paths costs a route
and removes a class of "works in Claude, not in ChatGPT" failures.

### Example


```python
import flowhunt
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
    api_instance = flowhunt.WellKnownApi(api_client)

    try:
        # Openid Configuration
        api_response = api_instance.openid_configuration()
        print("The response of WellKnownApi->openid_configuration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellKnownApi->openid_configuration: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, object]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

