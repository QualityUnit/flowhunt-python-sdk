# flowhunt.IntegrationsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**complete_integration_callback**](IntegrationsApi.md#complete_integration_callback) | **POST** /v2/integrations/{slug}/complete | Complete Integration Callback
[**content_updated**](IntegrationsApi.md#content_updated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated
[**create_integration**](IntegrationsApi.md#create_integration) | **POST** /v2/integrations/{slug}/integrate | Create Integration
[**customer_data_request**](IntegrationsApi.md#customer_data_request) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
[**customer_redact**](IntegrationsApi.md#customer_redact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
[**delete_integration**](IntegrationsApi.md#delete_integration) | **DELETE** /v2/integrations/{slug}/{integration_id} | Delete Integration
[**delete_jira_webhook**](IntegrationsApi.md#delete_jira_webhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook
[**get_actors**](IntegrationsApi.md#get_actors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors
[**get_airtable_bases**](IntegrationsApi.md#get_airtable_bases) | **GET** /v2/integrations/airtable/ | Get Airtable Bases
[**get_airtable_tables**](IntegrationsApi.md#get_airtable_tables) | **GET** /v2/integrations/airtable/bases/{base_id}/tables | Get Airtable Tables
[**get_all_integrations**](IntegrationsApi.md#get_all_integrations) | **GET** /v2/integrations/all | Get All Integrations
[**get_allowed_directories**](IntegrationsApi.md#get_allowed_directories) | **GET** /v2/integrations/google/allowed_directories | Get Allowed Directories
[**get_asana_project_tasks**](IntegrationsApi.md#get_asana_project_tasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks
[**get_asana_projects**](IntegrationsApi.md#get_asana_projects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects
[**get_asana_users**](IntegrationsApi.md#get_asana_users) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users
[**get_asana_workspaces**](IntegrationsApi.md#get_asana_workspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces
[**get_branches**](IntegrationsApi.md#get_branches) | **GET** /v2/integrations/gitlab/branches | Get Branches
[**get_calendars**](IntegrationsApi.md#get_calendars) | **GET** /v2/integrations/google/calendar | Get Calendars
[**get_clickup_spaces**](IntegrationsApi.md#get_clickup_spaces) | **GET** /v2/integrations/clickup/{integration_id}/spaces | Get Clickup Spaces
[**get_clickup_workspaces**](IntegrationsApi.md#get_clickup_workspaces) | **GET** /v2/integrations/clickup/ | Get Clickup Workspaces
[**get_confluence_pages**](IntegrationsApi.md#get_confluence_pages) | **GET** /v2/integrations/atlassian/confluence/spaces/{space_key}/pages | Get Confluence Pages
[**get_confluence_spaces**](IntegrationsApi.md#get_confluence_spaces) | **GET** /v2/integrations/atlassian/confluence/spaces | Get Confluence Spaces
[**get_drive_folders**](IntegrationsApi.md#get_drive_folders) | **GET** /v2/integrations/google/drive_folders | Get Drive Folders
[**get_hubspot_custom_channel_connect**](IntegrationsApi.md#get_hubspot_custom_channel_connect) | **GET** /v2/integrations/hubspot_custom_channel_connect | Get Hubspot Custom Channel Connect
[**get_integration**](IntegrationsApi.md#get_integration) | **GET** /v2/integrations/{slug}/{integration_id} | Get Integration
[**get_jira_assignees**](IntegrationsApi.md#get_jira_assignees) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/assignees | Get Jira Assignees
[**get_jira_issues**](IntegrationsApi.md#get_jira_issues) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/issues | Get Jira Issues
[**get_jira_projects**](IntegrationsApi.md#get_jira_projects) | **GET** /v2/integrations/atlassian/jira/projects | Get Jira Projects
[**get_jira_transitions**](IntegrationsApi.md#get_jira_transitions) | **GET** /v2/integrations/atlassian/jira/issues/{issue_key}/transitions | Get Jira Transitions
[**get_members**](IntegrationsApi.md#get_members) | **GET** /v2/integrations/wix/members | Get Members
[**get_picker_token**](IntegrationsApi.md#get_picker_token) | **GET** /v2/integrations/google/picker_token | Get Picker Token
[**get_powerbi_workspaces**](IntegrationsApi.md#get_powerbi_workspaces) | **GET** /v2/integrations/powerbi/workspaces | Get Powerbi Workspaces
[**get_profile_information**](IntegrationsApi.md#get_profile_information) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information
[**get_projects**](IntegrationsApi.md#get_projects) | **GET** /v2/integrations/gitlab/projects | Get Projects
[**get_repos**](IntegrationsApi.md#get_repos) | **GET** /v2/integrations/github/repos | Get Repos
[**get_sheets**](IntegrationsApi.md#get_sheets) | **GET** /v2/integrations/google/sheets/{document_id} | Get Sheets
[**get_shopify**](IntegrationsApi.md#get_shopify) | **GET** /v2/integrations/shopify/ | Get Shopify
[**get_slack_channels**](IntegrationsApi.md#get_slack_channels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels
[**get_slack_workspaces**](IntegrationsApi.md#get_slack_workspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces
[**get_wordpress_post_categories**](IntegrationsApi.md#get_wordpress_post_categories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories
[**get_wordpress_post_tags**](IntegrationsApi.md#get_wordpress_post_tags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags
[**get_wordpress_sites**](IntegrationsApi.md#get_wordpress_sites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites
[**integration_authorize**](IntegrationsApi.md#integration_authorize) | **GET** /v2/integrations/{slug}/authorize | Integration Authorize
[**integration_callback**](IntegrationsApi.md#integration_callback) | **GET** /v2/integrations/{slug}/callback | Integration Callback
[**list_jira_webhooks**](IntegrationsApi.md#list_jira_webhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks
[**list_product_fruits_kb_categories**](IntegrationsApi.md#list_product_fruits_kb_categories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories
[**list_product_fruits_kb_languages**](IntegrationsApi.md#list_product_fruits_kb_languages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages
[**list_zendesk_kb_categories**](IntegrationsApi.md#list_zendesk_kb_categories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
[**list_zendesk_kb_labels**](IntegrationsApi.md#list_zendesk_kb_labels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
[**list_zendesk_kb_locales**](IntegrationsApi.md#list_zendesk_kb_locales) | **GET** /v2/integrations/zendesk/kb/locales | List Zendesk Kb Locales
[**list_zendesk_kb_sections**](IntegrationsApi.md#list_zendesk_kb_sections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
[**messaging_webhook**](IntegrationsApi.md#messaging_webhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
[**messaging_webhook_head**](IntegrationsApi.md#messaging_webhook_head) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head
[**resolve_integration_gateway_token**](IntegrationsApi.md#resolve_integration_gateway_token) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token
[**search_integrations**](IntegrationsApi.md#search_integrations) | **POST** /v2/integrations/{slug} | Search Integrations
[**shop_redact**](IntegrationsApi.md#shop_redact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
[**update_admin_consent**](IntegrationsApi.md#update_admin_consent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent
[**update_allowed_directories**](IntegrationsApi.md#update_allowed_directories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories


# **complete_integration_callback**
> IntegrationFlowResponse complete_integration_callback(slug, integration_callback_complete_request)

Complete Integration Callback

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.integration_callback_complete_request import IntegrationCallbackCompleteRequest
from flowhunt.models.integration_flow_response import IntegrationFlowResponse
from flowhunt.models.integration_slug import IntegrationSlug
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 
    integration_callback_complete_request = flowhunt.IntegrationCallbackCompleteRequest() # IntegrationCallbackCompleteRequest | 

    try:
        # Complete Integration Callback
        api_response = api_instance.complete_integration_callback(slug, integration_callback_complete_request)
        print("The response of IntegrationsApi->complete_integration_callback:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->complete_integration_callback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 
 **integration_callback_complete_request** | [**IntegrationCallbackCompleteRequest**](IntegrationCallbackCompleteRequest.md)|  | 

### Return type

[**IntegrationFlowResponse**](IntegrationFlowResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **content_updated**
> object content_updated(content_update_payload, x_shopify_topic=x_shopify_topic, x_shopify_shop_domain=x_shopify_shop_domain, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Content Updated

Queue a re-apply for a product, collection, page or article that changed.

An unknown topic is acknowledged and dropped rather than refused, so a
subscription added on the Shopify side ahead of a deploy does not pile up
retries.

### Example


```python
import flowhunt
from flowhunt.models.content_update_payload import ContentUpdatePayload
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    content_update_payload = flowhunt.ContentUpdatePayload() # ContentUpdatePayload | 
    x_shopify_topic = '' # str |  (optional) (default to '')
    x_shopify_shop_domain = '' # str |  (optional) (default to '')
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Content Updated
        api_response = api_instance.content_updated(content_update_payload, x_shopify_topic=x_shopify_topic, x_shopify_shop_domain=x_shopify_shop_domain, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of IntegrationsApi->content_updated:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->content_updated: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **content_update_payload** | [**ContentUpdatePayload**](ContentUpdatePayload.md)|  | 
 **x_shopify_topic** | **str**|  | [optional] [default to &#39;&#39;]
 **x_shopify_shop_domain** | **str**|  | [optional] [default to &#39;&#39;]
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_integration**
> IntegrationFlowResponse create_integration(slug, workspace_id, redirect_uri=redirect_uri)

Create Integration

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.integration_flow_response import IntegrationFlowResponse
from flowhunt.models.integration_slug import IntegrationSlug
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 
    workspace_id = 'workspace_id_example' # str | 
    redirect_uri = 'redirect_uri_example' # str |  (optional)

    try:
        # Create Integration
        api_response = api_instance.create_integration(slug, workspace_id, redirect_uri=redirect_uri)
        print("The response of IntegrationsApi->create_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->create_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 
 **workspace_id** | **str**|  | 
 **redirect_uri** | **str**|  | [optional] 

### Return type

[**IntegrationFlowResponse**](IntegrationFlowResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **customer_data_request**
> object customer_data_request(customer_data_request_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Customer Data Request

Handle a ``customers/data_request`` webhook from Shopify.

Called when a shopper asks the store owner for the data an app holds on them.

### Example


```python
import flowhunt
from flowhunt.models.customer_data_request_payload import CustomerDataRequestPayload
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    customer_data_request_payload = flowhunt.CustomerDataRequestPayload() # CustomerDataRequestPayload | 
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Customer Data Request
        api_response = api_instance.customer_data_request(customer_data_request_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of IntegrationsApi->customer_data_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->customer_data_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_data_request_payload** | [**CustomerDataRequestPayload**](CustomerDataRequestPayload.md)|  | 
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **customer_redact**
> object customer_redact(customer_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Customer Redact

Handle a ``customers/redact`` webhook from Shopify.

Called when a shopper asks for their data to be erased.

### Example


```python
import flowhunt
from flowhunt.models.customer_redact_payload import CustomerRedactPayload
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    customer_redact_payload = flowhunt.CustomerRedactPayload() # CustomerRedactPayload | 
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Customer Redact
        api_response = api_instance.customer_redact(customer_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of IntegrationsApi->customer_redact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->customer_redact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_redact_payload** | [**CustomerRedactPayload**](CustomerRedactPayload.md)|  | 
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_integration**
> Completed delete_integration(slug, integration_id, workspace_id, disconnect_amicited=disconnect_amicited)

Delete Integration

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.completed import Completed
from flowhunt.models.integration_slug import IntegrationSlug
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    disconnect_amicited = False # bool |  (optional) (default to False)

    try:
        # Delete Integration
        api_response = api_instance.delete_integration(slug, integration_id, workspace_id, disconnect_amicited=disconnect_amicited)
        print("The response of IntegrationsApi->delete_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->delete_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **disconnect_amicited** | **bool**|  | [optional] [default to False]

### Return type

[**Completed**](Completed.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_jira_webhook**
> delete_jira_webhook(webhook_id, workspace_id)

Delete Jira Webhook

Delete a registered Jira webhook by ID.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    webhook_id = 56 # int | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Delete Jira Webhook
        api_instance.delete_jira_webhook(webhook_id, workspace_id)
    except Exception as e:
        print("Exception when calling IntegrationsApi->delete_jira_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **int**|  | 
 **workspace_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_actors**
> HubSpotActorsResponse get_actors(workspace_id)

Get Actors

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.hub_spot_actors_response import HubSpotActorsResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Actors
        api_response = api_instance.get_actors(workspace_id)
        print("The response of IntegrationsApi->get_actors:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_actors: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**HubSpotActorsResponse**](HubSpotActorsResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_airtable_bases**
> AirtableBasesResponse get_airtable_bases(workspace_id)

Get Airtable Bases

Get all Airtable bases accessible through the workspace's Airtable integration.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.airtable_bases_response import AirtableBasesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Airtable Bases
        api_response = api_instance.get_airtable_bases(workspace_id)
        print("The response of IntegrationsApi->get_airtable_bases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_airtable_bases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**AirtableBasesResponse**](AirtableBasesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_airtable_tables**
> AirtableTablesResponse get_airtable_tables(base_id, workspace_id)

Get Airtable Tables

Get all tables for a specific Airtable base.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.airtable_tables_response import AirtableTablesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    base_id = 'base_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Airtable Tables
        api_response = api_instance.get_airtable_tables(base_id, workspace_id)
        print("The response of IntegrationsApi->get_airtable_tables:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_airtable_tables: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **base_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**AirtableTablesResponse**](AirtableTablesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_integrations**
> List[IntegrationResponse] get_all_integrations(workspace_id)

Get All Integrations

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.integration_response import IntegrationResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get All Integrations
        api_response = api_instance.get_all_integrations(workspace_id)
        print("The response of IntegrationsApi->get_all_integrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_all_integrations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[IntegrationResponse]**](IntegrationResponse.md)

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

# **get_allowed_directories**
> GoogleAllowedDirectoriesResponse get_allowed_directories(workspace_id)

Get Allowed Directories

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_allowed_directories_response import GoogleAllowedDirectoriesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Allowed Directories
        api_response = api_instance.get_allowed_directories(workspace_id)
        print("The response of IntegrationsApi->get_allowed_directories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_allowed_directories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**GoogleAllowedDirectoriesResponse**](GoogleAllowedDirectoriesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_asana_project_tasks**
> List[AsanaTaskResponse] get_asana_project_tasks(integration_id, project_gid, workspace_id)

Get Asana Project Tasks

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.asana_task_response import AsanaTaskResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    integration_id = 'integration_id_example' # str | 
    project_gid = 'project_gid_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Asana Project Tasks
        api_response = api_instance.get_asana_project_tasks(integration_id, project_gid, workspace_id)
        print("The response of IntegrationsApi->get_asana_project_tasks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_asana_project_tasks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**|  | 
 **project_gid** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[AsanaTaskResponse]**](AsanaTaskResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_asana_projects**
> List[AsanaProjectResponse] get_asana_projects(integration_id, workspace_id)

Get Asana Projects

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.asana_project_response import AsanaProjectResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Asana Projects
        api_response = api_instance.get_asana_projects(integration_id, workspace_id)
        print("The response of IntegrationsApi->get_asana_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_asana_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[AsanaProjectResponse]**](AsanaProjectResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_asana_users**
> List[AsanaUserResponse] get_asana_users(integration_id, workspace_id)

Get Asana Users

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.asana_user_response import AsanaUserResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Asana Users
        api_response = api_instance.get_asana_users(integration_id, workspace_id)
        print("The response of IntegrationsApi->get_asana_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_asana_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[AsanaUserResponse]**](AsanaUserResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_asana_workspaces**
> List[AsanaWorkspaceResponse] get_asana_workspaces(workspace_id)

Get Asana Workspaces

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.asana_workspace_response import AsanaWorkspaceResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Asana Workspaces
        api_response = api_instance.get_asana_workspaces(workspace_id)
        print("The response of IntegrationsApi->get_asana_workspaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_asana_workspaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[AsanaWorkspaceResponse]**](AsanaWorkspaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_branches**
> GitLabBranchesResponse get_branches(workspace_id, project_id)

Get Branches

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.git_lab_branches_response import GitLabBranchesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    project_id = 'project_id_example' # str | 

    try:
        # Get Branches
        api_response = api_instance.get_branches(workspace_id, project_id)
        print("The response of IntegrationsApi->get_branches:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_branches: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **project_id** | **str**|  | 

### Return type

[**GitLabBranchesResponse**](GitLabBranchesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_calendars**
> GoogleCalendarsResponse get_calendars(workspace_id)

Get Calendars

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_calendars_response import GoogleCalendarsResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Calendars
        api_response = api_instance.get_calendars(workspace_id)
        print("The response of IntegrationsApi->get_calendars:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_calendars: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**GoogleCalendarsResponse**](GoogleCalendarsResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_clickup_spaces**
> List[ClickUpSpaceResponse] get_clickup_spaces(integration_id, workspace_id)

Get Clickup Spaces

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.click_up_space_response import ClickUpSpaceResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Clickup Spaces
        api_response = api_instance.get_clickup_spaces(integration_id, workspace_id)
        print("The response of IntegrationsApi->get_clickup_spaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_clickup_spaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[ClickUpSpaceResponse]**](ClickUpSpaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_clickup_workspaces**
> List[ClickUpWorkspaceResponse] get_clickup_workspaces(workspace_id)

Get Clickup Workspaces

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.click_up_workspace_response import ClickUpWorkspaceResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Clickup Workspaces
        api_response = api_instance.get_clickup_workspaces(workspace_id)
        print("The response of IntegrationsApi->get_clickup_workspaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_clickup_workspaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[ClickUpWorkspaceResponse]**](ClickUpWorkspaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_confluence_pages**
> ConfluencePagesResponse get_confluence_pages(space_key, workspace_id)

Get Confluence Pages

Get all pages in a Confluence space.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.confluence_pages_response import ConfluencePagesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    space_key = 'space_key_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Confluence Pages
        api_response = api_instance.get_confluence_pages(space_key, workspace_id)
        print("The response of IntegrationsApi->get_confluence_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_confluence_pages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **space_key** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**ConfluencePagesResponse**](ConfluencePagesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_confluence_spaces**
> ConfluenceSpacesResponse get_confluence_spaces(workspace_id)

Get Confluence Spaces

Get all Confluence spaces accessible through the workspace's Atlassian integration.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.confluence_spaces_response import ConfluenceSpacesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Confluence Spaces
        api_response = api_instance.get_confluence_spaces(workspace_id)
        print("The response of IntegrationsApi->get_confluence_spaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_confluence_spaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**ConfluenceSpacesResponse**](ConfluenceSpacesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_drive_folders**
> GoogleDriveFoldersResponse get_drive_folders(workspace_id)

Get Drive Folders

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_drive_folders_response import GoogleDriveFoldersResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Drive Folders
        api_response = api_instance.get_drive_folders(workspace_id)
        print("The response of IntegrationsApi->get_drive_folders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_drive_folders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**GoogleDriveFoldersResponse**](GoogleDriveFoldersResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_hubspot_custom_channel_connect**
> object get_hubspot_custom_channel_connect()

Get Hubspot Custom Channel Connect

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
    api_instance = flowhunt.IntegrationsApi(api_client)

    try:
        # Get Hubspot Custom Channel Connect
        api_response = api_instance.get_hubspot_custom_channel_connect()
        print("The response of IntegrationsApi->get_hubspot_custom_channel_connect:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_hubspot_custom_channel_connect: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**object**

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

# **get_integration**
> IntegrationDetailResponse get_integration(slug, integration_id, workspace_id)

Get Integration

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.integration_detail_response import IntegrationDetailResponse
from flowhunt.models.integration_slug import IntegrationSlug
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Integration
        api_response = api_instance.get_integration(slug, integration_id, workspace_id)
        print("The response of IntegrationsApi->get_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**IntegrationDetailResponse**](IntegrationDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_jira_assignees**
> JiraAssigneesResponse get_jira_assignees(project_key, workspace_id)

Get Jira Assignees

Get assignable users for a Jira project.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.jira_assignees_response import JiraAssigneesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    project_key = 'project_key_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Jira Assignees
        api_response = api_instance.get_jira_assignees(project_key, workspace_id)
        print("The response of IntegrationsApi->get_jira_assignees:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_jira_assignees: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_key** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**JiraAssigneesResponse**](JiraAssigneesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_jira_issues**
> JiraIssuesResponse get_jira_issues(project_key, workspace_id)

Get Jira Issues

Get issues for a Jira project.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.jira_issues_response import JiraIssuesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    project_key = 'project_key_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Jira Issues
        api_response = api_instance.get_jira_issues(project_key, workspace_id)
        print("The response of IntegrationsApi->get_jira_issues:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_jira_issues: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_key** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**JiraIssuesResponse**](JiraIssuesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_jira_projects**
> JiraProjectsResponse get_jira_projects(workspace_id)

Get Jira Projects

Get all Jira projects accessible through the workspace's Atlassian integration.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.jira_projects_response import JiraProjectsResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Jira Projects
        api_response = api_instance.get_jira_projects(workspace_id)
        print("The response of IntegrationsApi->get_jira_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_jira_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**JiraProjectsResponse**](JiraProjectsResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_jira_transitions**
> JiraTransitionsResponse get_jira_transitions(issue_key, workspace_id)

Get Jira Transitions

Get available transitions for a Jira issue.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.jira_transitions_response import JiraTransitionsResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    issue_key = 'issue_key_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Jira Transitions
        api_response = api_instance.get_jira_transitions(issue_key, workspace_id)
        print("The response of IntegrationsApi->get_jira_transitions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_jira_transitions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **issue_key** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**JiraTransitionsResponse**](JiraTransitionsResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_members**
> WixMembersResponse get_members(workspace_id)

Get Members

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.wix_members_response import WixMembersResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Members
        api_response = api_instance.get_members(workspace_id)
        print("The response of IntegrationsApi->get_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**WixMembersResponse**](WixMembersResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_picker_token**
> GooglePickerTokenResponse get_picker_token(workspace_id)

Get Picker Token

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_picker_token_response import GooglePickerTokenResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Picker Token
        api_response = api_instance.get_picker_token(workspace_id)
        print("The response of IntegrationsApi->get_picker_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_picker_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**GooglePickerTokenResponse**](GooglePickerTokenResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_powerbi_workspaces**
> PowerBIWorkspacesResponse get_powerbi_workspaces(workspace_id)

Get Powerbi Workspaces

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.power_bi_workspaces_response import PowerBIWorkspacesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Powerbi Workspaces
        api_response = api_instance.get_powerbi_workspaces(workspace_id)
        print("The response of IntegrationsApi->get_powerbi_workspaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_powerbi_workspaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**PowerBIWorkspacesResponse**](PowerBIWorkspacesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_profile_information**
> InstagramProfileInformationResponse get_profile_information(workspace_id)

Get Profile Information

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.instagram_profile_information_response import InstagramProfileInformationResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Profile Information
        api_response = api_instance.get_profile_information(workspace_id)
        print("The response of IntegrationsApi->get_profile_information:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_profile_information: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**InstagramProfileInformationResponse**](InstagramProfileInformationResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_projects**
> GitLabProjectsResponse get_projects(workspace_id)

Get Projects

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.git_lab_projects_response import GitLabProjectsResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Projects
        api_response = api_instance.get_projects(workspace_id)
        print("The response of IntegrationsApi->get_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**GitLabProjectsResponse**](GitLabProjectsResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_repos**
> GitHubReposResponse get_repos(workspace_id)

Get Repos

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.git_hub_repos_response import GitHubReposResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Repos
        api_response = api_instance.get_repos(workspace_id)
        print("The response of IntegrationsApi->get_repos:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_repos: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**GitHubReposResponse**](GitHubReposResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_sheets**
> GoogleSheetsResponse get_sheets(document_id, workspace_id)

Get Sheets

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_sheets_response import GoogleSheetsResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    document_id = 'document_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Sheets
        api_response = api_instance.get_sheets(document_id, workspace_id)
        print("The response of IntegrationsApi->get_sheets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_sheets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**GoogleSheetsResponse**](GoogleSheetsResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_shopify**
> ShopifyIntegrationResponse get_shopify(workspace_id)

Get Shopify

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.shopify_integration_response import ShopifyIntegrationResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Shopify
        api_response = api_instance.get_shopify(workspace_id)
        print("The response of IntegrationsApi->get_shopify:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_shopify: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**ShopifyIntegrationResponse**](ShopifyIntegrationResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_slack_channels**
> List[SlackChannelResponse] get_slack_channels(slack_team_id, workspace_id, types=types)

Get Slack Channels

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.slack_channel_response import SlackChannelResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    slack_team_id = 'slack_team_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 
    types = 'public_channel,private_channel' # str |  (optional) (default to 'public_channel,private_channel')

    try:
        # Get Slack Channels
        api_response = api_instance.get_slack_channels(slack_team_id, workspace_id, types=types)
        print("The response of IntegrationsApi->get_slack_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_slack_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slack_team_id** | **str**|  | 
 **workspace_id** | **str**|  | 
 **types** | **str**|  | [optional] [default to &#39;public_channel,private_channel&#39;]

### Return type

[**List[SlackChannelResponse]**](SlackChannelResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_slack_workspaces**
> List[SlackWorkspaceResponse] get_slack_workspaces(workspace_id)

Get Slack Workspaces

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.slack_workspace_response import SlackWorkspaceResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Slack Workspaces
        api_response = api_instance.get_slack_workspaces(workspace_id)
        print("The response of IntegrationsApi->get_slack_workspaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_slack_workspaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[SlackWorkspaceResponse]**](SlackWorkspaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_wordpress_post_categories**
> List[WordPressCategoryResponse] get_wordpress_post_categories(integration_id, workspace_id)

Get Wordpress Post Categories

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.word_press_category_response import WordPressCategoryResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Wordpress Post Categories
        api_response = api_instance.get_wordpress_post_categories(integration_id, workspace_id)
        print("The response of IntegrationsApi->get_wordpress_post_categories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_wordpress_post_categories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[WordPressCategoryResponse]**](WordPressCategoryResponse.md)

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

# **get_wordpress_post_tags**
> List[WordPressTagsResponse] get_wordpress_post_tags(integration_id, workspace_id)

Get Wordpress Post Tags

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.word_press_tags_response import WordPressTagsResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    integration_id = 'integration_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Wordpress Post Tags
        api_response = api_instance.get_wordpress_post_tags(integration_id, workspace_id)
        print("The response of IntegrationsApi->get_wordpress_post_tags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_wordpress_post_tags: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **str**|  | 
 **workspace_id** | **str**|  | 

### Return type

[**List[WordPressTagsResponse]**](WordPressTagsResponse.md)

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

# **get_wordpress_sites**
> List[WordPressSiteResponse] get_wordpress_sites(workspace_id)

Get Wordpress Sites

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.word_press_site_response import WordPressSiteResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # Get Wordpress Sites
        api_response = api_instance.get_wordpress_sites(workspace_id)
        print("The response of IntegrationsApi->get_wordpress_sites:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->get_wordpress_sites: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[WordPressSiteResponse]**](WordPressSiteResponse.md)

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

# **integration_authorize**
> object integration_authorize(slug, state)

Integration Authorize

### Example


```python
import flowhunt
from flowhunt.models.integration_slug import IntegrationSlug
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 
    state = 'state_example' # str | 

    try:
        # Integration Authorize
        api_response = api_instance.integration_authorize(slug, state)
        print("The response of IntegrationsApi->integration_authorize:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->integration_authorize: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 
 **state** | **str**|  | 

### Return type

**object**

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

# **integration_callback**
> object integration_callback(slug)

Integration Callback

### Example


```python
import flowhunt
from flowhunt.models.integration_slug import IntegrationSlug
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 

    try:
        # Integration Callback
        api_response = api_instance.integration_callback(slug)
        print("The response of IntegrationsApi->integration_callback:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->integration_callback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 

### Return type

**object**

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

# **list_jira_webhooks**
> JiraWebhooksResponse list_jira_webhooks(workspace_id)

List Jira Webhooks

List all registered Jira webhooks for the workspace's Atlassian integration.

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.jira_webhooks_response import JiraWebhooksResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Jira Webhooks
        api_response = api_instance.list_jira_webhooks(workspace_id)
        print("The response of IntegrationsApi->list_jira_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_jira_webhooks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**JiraWebhooksResponse**](JiraWebhooksResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_product_fruits_kb_categories**
> List[ProductFruitsKBCategoryResponse] list_product_fruits_kb_categories(workspace_id)

List Product Fruits Kb Categories

List the workspace's Product Fruits knowledge base categories.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.product_fruits_kb_category_response import ProductFruitsKBCategoryResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Product Fruits Kb Categories
        api_response = api_instance.list_product_fruits_kb_categories(workspace_id)
        print("The response of IntegrationsApi->list_product_fruits_kb_categories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_product_fruits_kb_categories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[ProductFruitsKBCategoryResponse]**](ProductFruitsKBCategoryResponse.md)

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

# **list_product_fruits_kb_languages**
> ProductFruitsKBLanguagesResponse list_product_fruits_kb_languages(workspace_id)

List Product Fruits Kb Languages

List the language codes the workspace's knowledge base publishes in.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.product_fruits_kb_languages_response import ProductFruitsKBLanguagesResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Product Fruits Kb Languages
        api_response = api_instance.list_product_fruits_kb_languages(workspace_id)
        print("The response of IntegrationsApi->list_product_fruits_kb_languages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_product_fruits_kb_languages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**ProductFruitsKBLanguagesResponse**](ProductFruitsKBLanguagesResponse.md)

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

# **list_zendesk_kb_categories**
> List[ZendeskKBCategoryResponse] list_zendesk_kb_categories(workspace_id, locale=locale)

List Zendesk Kb Categories

List the workspace's Zendesk knowledge base categories.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.zendesk_kb_category_response import ZendeskKBCategoryResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    locale = 'locale_example' # str | Locale filter (e.g. en-us) (optional)

    try:
        # List Zendesk Kb Categories
        api_response = api_instance.list_zendesk_kb_categories(workspace_id, locale=locale)
        print("The response of IntegrationsApi->list_zendesk_kb_categories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_zendesk_kb_categories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **locale** | **str**| Locale filter (e.g. en-us) | [optional] 

### Return type

[**List[ZendeskKBCategoryResponse]**](ZendeskKBCategoryResponse.md)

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

# **list_zendesk_kb_labels**
> List[ZendeskKBLabelResponse] list_zendesk_kb_labels(workspace_id)

List Zendesk Kb Labels

List the labels the workspace's Zendesk knowledge base articles use.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.zendesk_kb_label_response import ZendeskKBLabelResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Zendesk Kb Labels
        api_response = api_instance.list_zendesk_kb_labels(workspace_id)
        print("The response of IntegrationsApi->list_zendesk_kb_labels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_zendesk_kb_labels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**List[ZendeskKBLabelResponse]**](ZendeskKBLabelResponse.md)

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

# **list_zendesk_kb_locales**
> ZendeskKBLocalesResponse list_zendesk_kb_locales(workspace_id)

List Zendesk Kb Locales

List the locales the workspace's Zendesk knowledge base publishes in.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.zendesk_kb_locales_response import ZendeskKBLocalesResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 

    try:
        # List Zendesk Kb Locales
        api_response = api_instance.list_zendesk_kb_locales(workspace_id)
        print("The response of IntegrationsApi->list_zendesk_kb_locales:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_zendesk_kb_locales: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 

### Return type

[**ZendeskKBLocalesResponse**](ZendeskKBLocalesResponse.md)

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

# **list_zendesk_kb_sections**
> List[ZendeskKBSectionResponse] list_zendesk_kb_sections(workspace_id, category_id=category_id)

List Zendesk Kb Sections

List the workspace's Zendesk knowledge base sections.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.zendesk_kb_section_response import ZendeskKBSectionResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    category_id = 56 # int | Category ID to filter sections (optional)

    try:
        # List Zendesk Kb Sections
        api_response = api_instance.list_zendesk_kb_sections(workspace_id, category_id=category_id)
        print("The response of IntegrationsApi->list_zendesk_kb_sections:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->list_zendesk_kb_sections: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **category_id** | **int**| Category ID to filter sections | [optional] 

### Return type

[**List[ZendeskKBSectionResponse]**](ZendeskKBSectionResponse.md)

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

# **messaging_webhook**
> object messaging_webhook()

Messaging Webhook

Zendesk Sunshine Conversations (Messaging API) webhook endpoint.

Receives webhook events from the Sunshine Conversations API:
- conversation:message -- agent replies to escalated conversations
- switchboard:passControl -- control handed back to our bot
- switchboard:releaseControl -- agent releases control

Agent messages are routed back to the originating FlowHunt session
via the ZendeskAgentReply trigger.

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
    api_instance = flowhunt.IntegrationsApi(api_client)

    try:
        # Messaging Webhook
        api_response = api_instance.messaging_webhook()
        print("The response of IntegrationsApi->messaging_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->messaging_webhook: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**object**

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

# **messaging_webhook_head**
> object messaging_webhook_head()

Messaging Webhook Head

Health check endpoint for Zendesk webhook registration.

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
    api_instance = flowhunt.IntegrationsApi(api_client)

    try:
        # Messaging Webhook Head
        api_response = api_instance.messaging_webhook_head()
        print("The response of IntegrationsApi->messaging_webhook_head:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->messaging_webhook_head: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**object**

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

# **resolve_integration_gateway_token**
> IntegrationGatewayResponse resolve_integration_gateway_token(token)

Resolve an integration gateway token

Resolves a temporary token issued by an AI agent when a required integration is missing.  Returns the workspace and slug so the frontend can redirect to the integration setup page.

### Example


```python
import flowhunt
from flowhunt.models.integration_gateway_response import IntegrationGatewayResponse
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    token = 'token_example' # str | 

    try:
        # Resolve an integration gateway token
        api_response = api_instance.resolve_integration_gateway_token(token)
        print("The response of IntegrationsApi->resolve_integration_gateway_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->resolve_integration_gateway_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**|  | 

### Return type

[**IntegrationGatewayResponse**](IntegrationGatewayResponse.md)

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

# **search_integrations**
> List[IntegrationDetailResponse] search_integrations(slug, workspace_id, integration_search_request)

Search Integrations

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.integration_detail_response import IntegrationDetailResponse
from flowhunt.models.integration_search_request import IntegrationSearchRequest
from flowhunt.models.integration_slug import IntegrationSlug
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    slug = flowhunt.IntegrationSlug() # IntegrationSlug | 
    workspace_id = 'workspace_id_example' # str | 
    integration_search_request = flowhunt.IntegrationSearchRequest() # IntegrationSearchRequest | 

    try:
        # Search Integrations
        api_response = api_instance.search_integrations(slug, workspace_id, integration_search_request)
        print("The response of IntegrationsApi->search_integrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->search_integrations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | [**IntegrationSlug**](.md)|  | 
 **workspace_id** | **str**|  | 
 **integration_search_request** | [**IntegrationSearchRequest**](IntegrationSearchRequest.md)|  | 

### Return type

[**List[IntegrationDetailResponse]**](IntegrationDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **shop_redact**
> object shop_redact(shop_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)

Shop Redact

Handle a ``shop/redact`` webhook from Shopify.

Sent 48 hours after a store owner uninstalls the app.

### Example


```python
import flowhunt
from flowhunt.models.shop_redact_payload import ShopRedactPayload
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
    api_instance = flowhunt.IntegrationsApi(api_client)
    shop_redact_payload = flowhunt.ShopRedactPayload() # ShopRedactPayload | 
    x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example' # str |  (optional)

    try:
        # Shop Redact
        api_response = api_instance.shop_redact(shop_redact_payload, x_shopify_hmac_sha256=x_shopify_hmac_sha256)
        print("The response of IntegrationsApi->shop_redact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->shop_redact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shop_redact_payload** | [**ShopRedactPayload**](ShopRedactPayload.md)|  | 
 **x_shopify_hmac_sha256** | **str**|  | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_admin_consent**
> IntegrationDetailResponse update_admin_consent(workspace_id, integration_id)

Update Admin Consent

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.integration_detail_response import IntegrationDetailResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    integration_id = 'integration_id_example' # str | 

    try:
        # Update Admin Consent
        api_response = api_instance.update_admin_consent(workspace_id, integration_id)
        print("The response of IntegrationsApi->update_admin_consent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->update_admin_consent: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **integration_id** | **str**|  | 

### Return type

[**IntegrationDetailResponse**](IntegrationDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_allowed_directories**
> GoogleAllowedDirectoriesResponse update_allowed_directories(workspace_id, google_allowed_directories_request)

Update Allowed Directories

### Example

* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.google_allowed_directories_request import GoogleAllowedDirectoriesRequest
from flowhunt.models.google_allowed_directories_response import GoogleAllowedDirectoriesResponse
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

# Configure Bearer authorization: HTTPBearer
configuration = flowhunt.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with flowhunt.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flowhunt.IntegrationsApi(api_client)
    workspace_id = 'workspace_id_example' # str | 
    google_allowed_directories_request = flowhunt.GoogleAllowedDirectoriesRequest() # GoogleAllowedDirectoriesRequest | 

    try:
        # Update Allowed Directories
        api_response = api_instance.update_allowed_directories(workspace_id, google_allowed_directories_request)
        print("The response of IntegrationsApi->update_allowed_directories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntegrationsApi->update_allowed_directories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**|  | 
 **google_allowed_directories_request** | [**GoogleAllowedDirectoriesRequest**](GoogleAllowedDirectoriesRequest.md)|  | 

### Return type

[**GoogleAllowedDirectoriesResponse**](GoogleAllowedDirectoriesResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

