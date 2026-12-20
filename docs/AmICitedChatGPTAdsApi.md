# flowhunt.AmICitedChatGPTAdsApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**archive_chatgpt_ads_custom_audience**](AmICitedChatGPTAdsApi.md#archive_chatgpt_ads_custom_audience) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/archive | Archive Chatgpt Ads Custom Audience
[**change_chatgpt_ads_custom_audience_members**](AmICitedChatGPTAdsApi.md#change_chatgpt_ads_custom_audience_members) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/members | Change Chatgpt Ads Custom Audience Members
[**create_chatgpt_ad**](AmICitedChatGPTAdsApi.md#create_chatgpt_ad) | **POST** /v2/amicited/chatgpt-platform/creatives | Create Chatgpt Ad
[**create_chatgpt_ad_group**](AmICitedChatGPTAdsApi.md#create_chatgpt_ad_group) | **POST** /v2/amicited/chatgpt-platform/ad-groups | Create Chatgpt Ad Group
[**create_chatgpt_ads_campaign**](AmICitedChatGPTAdsApi.md#create_chatgpt_ads_campaign) | **POST** /v2/amicited/chatgpt-platform/campaigns | Create Chatgpt Ads Campaign
[**create_chatgpt_ads_conversions_api_key**](AmICitedChatGPTAdsApi.md#create_chatgpt_ads_conversions_api_key) | **POST** /v2/amicited/chatgpt-platform/conversions/api-keys | Create Chatgpt Ads Conversions Api Key
[**create_chatgpt_ads_custom_audience**](AmICitedChatGPTAdsApi.md#create_chatgpt_ads_custom_audience) | **POST** /v2/amicited/chatgpt-platform/audiences | Create Chatgpt Ads Custom Audience
[**create_chatgpt_ads_event_setting**](AmICitedChatGPTAdsApi.md#create_chatgpt_ads_event_setting) | **POST** /v2/amicited/chatgpt-platform/conversions/event-settings | Create Chatgpt Ads Event Setting
[**create_chatgpt_ads_pixel**](AmICitedChatGPTAdsApi.md#create_chatgpt_ads_pixel) | **POST** /v2/amicited/chatgpt-platform/conversions/pixels | Create Chatgpt Ads Pixel
[**get_ads_semantic_map**](AmICitedChatGPTAdsApi.md#get_ads_semantic_map) | **GET** /v2/amicited/chatgpt-platform/semantic-map | Get Ads Semantic Map
[**get_ads_semantic_map_status**](AmICitedChatGPTAdsApi.md#get_ads_semantic_map_status) | **GET** /v2/amicited/chatgpt-platform/semantic-map/status | Get Ads Semantic Map Status
[**get_chatgpt_ads_bulk_job**](AmICitedChatGPTAdsApi.md#get_chatgpt_ads_bulk_job) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id} | Get Chatgpt Ads Bulk Job
[**get_chatgpt_ads_connection**](AmICitedChatGPTAdsApi.md#get_chatgpt_ads_connection) | **GET** /v2/amicited/chatgpt-platform/connection | Get Chatgpt Ads Connection
[**get_chatgpt_ads_custom_audience**](AmICitedChatGPTAdsApi.md#get_chatgpt_ads_custom_audience) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id} | Get Chatgpt Ads Custom Audience
[**get_chatgpt_ads_custom_audience_operation**](AmICitedChatGPTAdsApi.md#get_chatgpt_ads_custom_audience_operation) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id}/operations/{operation_id} | Get Chatgpt Ads Custom Audience Operation
[**get_chatgpt_ads_entity**](AmICitedChatGPTAdsApi.md#get_chatgpt_ads_entity) | **GET** /v2/amicited/chatgpt-platform/{resource}/{resource_id} | Get Chatgpt Ads Entity
[**list_chatgpt_ad_groups**](AmICitedChatGPTAdsApi.md#list_chatgpt_ad_groups) | **GET** /v2/amicited/chatgpt-platform/ad-groups | List Chatgpt Ad Groups
[**list_chatgpt_ads**](AmICitedChatGPTAdsApi.md#list_chatgpt_ads) | **GET** /v2/amicited/chatgpt-platform/creatives | List Chatgpt Ads
[**list_chatgpt_ads_bulk_job_operations**](AmICitedChatGPTAdsApi.md#list_chatgpt_ads_bulk_job_operations) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id}/operations | List Chatgpt Ads Bulk Job Operations
[**list_chatgpt_ads_campaigns**](AmICitedChatGPTAdsApi.md#list_chatgpt_ads_campaigns) | **GET** /v2/amicited/chatgpt-platform/campaigns | List Chatgpt Ads Campaigns
[**list_chatgpt_ads_custom_audiences**](AmICitedChatGPTAdsApi.md#list_chatgpt_ads_custom_audiences) | **GET** /v2/amicited/chatgpt-platform/audiences | List Chatgpt Ads Custom Audiences
[**list_chatgpt_ads_event_settings**](AmICitedChatGPTAdsApi.md#list_chatgpt_ads_event_settings) | **GET** /v2/amicited/chatgpt-platform/conversions/event-settings | List Chatgpt Ads Event Settings
[**list_chatgpt_ads_recent_pixel_events**](AmICitedChatGPTAdsApi.md#list_chatgpt_ads_recent_pixel_events) | **GET** /v2/amicited/chatgpt-platform/conversions/events | List Chatgpt Ads Recent Pixel Events
[**merge_chatgpt_ads_custom_audiences**](AmICitedChatGPTAdsApi.md#merge_chatgpt_ads_custom_audiences) | **POST** /v2/amicited/chatgpt-platform/audiences/merge | Merge Chatgpt Ads Custom Audiences
[**preview_chatgpt_ad**](AmICitedChatGPTAdsApi.md#preview_chatgpt_ad) | **POST** /v2/amicited/chatgpt-platform/ads/{ad_id}/preview | Preview Chatgpt Ad
[**query_chatgpt_ads_conversion_insights**](AmICitedChatGPTAdsApi.md#query_chatgpt_ads_conversion_insights) | **POST** /v2/amicited/chatgpt-platform/insights/conversions | Query Chatgpt Ads Conversion Insights
[**query_chatgpt_ads_insights**](AmICitedChatGPTAdsApi.md#query_chatgpt_ads_insights) | **POST** /v2/amicited/chatgpt-platform/insights | Query Chatgpt Ads Insights
[**regenerate_ads_semantic_map**](AmICitedChatGPTAdsApi.md#regenerate_ads_semantic_map) | **POST** /v2/amicited/chatgpt-platform/semantic-map/regenerate | Regenerate Ads Semantic Map
[**replace_chatgpt_ads_custom_audience_members**](AmICitedChatGPTAdsApi.md#replace_chatgpt_ads_custom_audience_members) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/replace | Replace Chatgpt Ads Custom Audience Members
[**search_chatgpt_ads_locations**](AmICitedChatGPTAdsApi.md#search_chatgpt_ads_locations) | **GET** /v2/amicited/chatgpt-platform/locations | Search Chatgpt Ads Locations
[**send_chatgpt_ads_conversion_events**](AmICitedChatGPTAdsApi.md#send_chatgpt_ads_conversion_events) | **POST** /v2/amicited/chatgpt-platform/conversions/events | Send Chatgpt Ads Conversion Events
[**set_chatgpt_ads_entity_status**](AmICitedChatGPTAdsApi.md#set_chatgpt_ads_entity_status) | **POST** /v2/amicited/chatgpt-platform/{resource}/{resource_id}/status | Set Chatgpt Ads Entity Status
[**submit_chatgpt_ads_bulk_job**](AmICitedChatGPTAdsApi.md#submit_chatgpt_ads_bulk_job) | **POST** /v2/amicited/chatgpt-platform/bulk-jobs | Submit Chatgpt Ads Bulk Job
[**suggest_chatgpt_ad_group_hints**](AmICitedChatGPTAdsApi.md#suggest_chatgpt_ad_group_hints) | **GET** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/hint-suggestions | Suggest Chatgpt Ad Group Hints
[**update_chatgpt_ad**](AmICitedChatGPTAdsApi.md#update_chatgpt_ad) | **POST** /v2/amicited/chatgpt-platform/creatives/{ad_id} | Update Chatgpt Ad
[**update_chatgpt_ad_group**](AmICitedChatGPTAdsApi.md#update_chatgpt_ad_group) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id} | Update Chatgpt Ad Group
[**update_chatgpt_ad_group_context_hints**](AmICitedChatGPTAdsApi.md#update_chatgpt_ad_group_context_hints) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/context-hints | Update Chatgpt Ad Group Context Hints
[**update_chatgpt_ads_campaign**](AmICitedChatGPTAdsApi.md#update_chatgpt_ads_campaign) | **POST** /v2/amicited/chatgpt-platform/campaigns/{campaign_id} | Update Chatgpt Ads Campaign
[**update_chatgpt_ads_feed_products**](AmICitedChatGPTAdsApi.md#update_chatgpt_ads_feed_products) | **PATCH** /v2/amicited/chatgpt-platform/feeds/{feed_id}/products | Update Chatgpt Ads Feed Products
[**upload_chatgpt_ads_creative**](AmICitedChatGPTAdsApi.md#upload_chatgpt_ads_creative) | **POST** /v2/amicited/chatgpt-platform/uploads | Upload Chatgpt Ads Creative
[**upload_chatgpt_ads_custom_audience_file**](AmICitedChatGPTAdsApi.md#upload_chatgpt_ads_custom_audience_file) | **POST** /v2/amicited/chatgpt-platform/audiences/upload | Upload Chatgpt Ads Custom Audience File


# **archive_chatgpt_ads_custom_audience**
> ChatGPTAdsCustomAudienceResponse archive_chatgpt_ads_custom_audience(audience_id, workspace_id)

Archive Chatgpt Ads Custom Audience

Archive a custom audience.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_response import ChatGPTAdsCustomAudienceResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    audience_id = 'audience_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Archive Chatgpt Ads Custom Audience
        api_response = api_instance.archive_chatgpt_ads_custom_audience(audience_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->archive_chatgpt_ads_custom_audience:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->archive_chatgpt_ads_custom_audience: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ChatGPTAdsCustomAudienceResponse**](ChatGPTAdsCustomAudienceResponse.md)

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

# **change_chatgpt_ads_custom_audience_members**
> ChatGPTAdsCustomAudienceOperationResponse change_chatgpt_ads_custom_audience_members(audience_id, workspace_id, chat_gpt_ads_custom_audience_members_request)

Change Chatgpt Ads Custom Audience Members

Add or remove file-backed or inline audience members.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_members_request import ChatGPTAdsCustomAudienceMembersRequest
from flowhunt.models.chat_gpt_ads_custom_audience_operation_response import ChatGPTAdsCustomAudienceOperationResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    audience_id = 'audience_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_custom_audience_members_request = flowhunt.ChatGPTAdsCustomAudienceMembersRequest() # ChatGPTAdsCustomAudienceMembersRequest | 

    try:
        # Change Chatgpt Ads Custom Audience Members
        api_response = api_instance.change_chatgpt_ads_custom_audience_members(audience_id, workspace_id, chat_gpt_ads_custom_audience_members_request)
        print("The response of AmICitedChatGPTAdsApi->change_chatgpt_ads_custom_audience_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->change_chatgpt_ads_custom_audience_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_custom_audience_members_request** | [**ChatGPTAdsCustomAudienceMembersRequest**](ChatGPTAdsCustomAudienceMembersRequest.md)|  | 

### Return type

[**ChatGPTAdsCustomAudienceOperationResponse**](ChatGPTAdsCustomAudienceOperationResponse.md)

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

# **create_chatgpt_ad**
> Dict[str, object] create_chatgpt_ad(workspace_id, chat_gpt_ads_ad_create_request)

Create Chatgpt Ad

Create an ad. The image is uploaded server-side, then the ad enters review.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_ad_create_request import ChatGPTAdsAdCreateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_ad_create_request = flowhunt.ChatGPTAdsAdCreateRequest() # ChatGPTAdsAdCreateRequest | 

    try:
        # Create Chatgpt Ad
        api_response = api_instance.create_chatgpt_ad(workspace_id, chat_gpt_ads_ad_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ad:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ad: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_ad_create_request** | [**ChatGPTAdsAdCreateRequest**](ChatGPTAdsAdCreateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **create_chatgpt_ad_group**
> Dict[str, object] create_chatgpt_ad_group(workspace_id, chat_gpt_ads_ad_group_create_request)

Create Chatgpt Ad Group

Create an ad group in a campaign, with its bid and optional hints.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_ad_group_create_request import ChatGPTAdsAdGroupCreateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_ad_group_create_request = flowhunt.ChatGPTAdsAdGroupCreateRequest() # ChatGPTAdsAdGroupCreateRequest | 

    try:
        # Create Chatgpt Ad Group
        api_response = api_instance.create_chatgpt_ad_group(workspace_id, chat_gpt_ads_ad_group_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ad_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ad_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_ad_group_create_request** | [**ChatGPTAdsAdGroupCreateRequest**](ChatGPTAdsAdGroupCreateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **create_chatgpt_ads_campaign**
> Dict[str, object] create_chatgpt_ads_campaign(workspace_id, chat_gpt_ads_campaign_create_request)

Create Chatgpt Ads Campaign

Create a campaign. It is created paused and spends nothing until started.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_campaign_create_request import ChatGPTAdsCampaignCreateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_campaign_create_request = flowhunt.ChatGPTAdsCampaignCreateRequest() # ChatGPTAdsCampaignCreateRequest | 

    try:
        # Create Chatgpt Ads Campaign
        api_response = api_instance.create_chatgpt_ads_campaign(workspace_id, chat_gpt_ads_campaign_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ads_campaign:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ads_campaign: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_campaign_create_request** | [**ChatGPTAdsCampaignCreateRequest**](ChatGPTAdsCampaignCreateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **create_chatgpt_ads_conversions_api_key**
> Dict[str, object] create_chatgpt_ads_conversions_api_key(workspace_id, chat_gpt_ads_api_key_create_request)

Create Chatgpt Ads Conversions Api Key

Mint a Conversions API key. The secret is returned once and never again.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_api_key_create_request import ChatGPTAdsApiKeyCreateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_api_key_create_request = flowhunt.ChatGPTAdsApiKeyCreateRequest() # ChatGPTAdsApiKeyCreateRequest | 

    try:
        # Create Chatgpt Ads Conversions Api Key
        api_response = api_instance.create_chatgpt_ads_conversions_api_key(workspace_id, chat_gpt_ads_api_key_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ads_conversions_api_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ads_conversions_api_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_api_key_create_request** | [**ChatGPTAdsApiKeyCreateRequest**](ChatGPTAdsApiKeyCreateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **create_chatgpt_ads_custom_audience**
> ChatGPTAdsCustomAudienceResponse create_chatgpt_ads_custom_audience(workspace_id, chat_gpt_ads_custom_audience_create_request)

Create Chatgpt Ads Custom Audience

Create an empty or uploaded-file-backed custom audience.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_create_request import ChatGPTAdsCustomAudienceCreateRequest
from flowhunt.models.chat_gpt_ads_custom_audience_response import ChatGPTAdsCustomAudienceResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_custom_audience_create_request = flowhunt.ChatGPTAdsCustomAudienceCreateRequest() # ChatGPTAdsCustomAudienceCreateRequest | 

    try:
        # Create Chatgpt Ads Custom Audience
        api_response = api_instance.create_chatgpt_ads_custom_audience(workspace_id, chat_gpt_ads_custom_audience_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ads_custom_audience:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ads_custom_audience: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_custom_audience_create_request** | [**ChatGPTAdsCustomAudienceCreateRequest**](ChatGPTAdsCustomAudienceCreateRequest.md)|  | 

### Return type

[**ChatGPTAdsCustomAudienceResponse**](ChatGPTAdsCustomAudienceResponse.md)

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

# **create_chatgpt_ads_event_setting**
> Dict[str, object] create_chatgpt_ads_event_setting(workspace_id, chat_gpt_ads_event_setting_create_request)

Create Chatgpt Ads Event Setting

Define a conversion event, which conversion bidding requires.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_event_setting_create_request import ChatGPTAdsEventSettingCreateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_event_setting_create_request = flowhunt.ChatGPTAdsEventSettingCreateRequest() # ChatGPTAdsEventSettingCreateRequest | 

    try:
        # Create Chatgpt Ads Event Setting
        api_response = api_instance.create_chatgpt_ads_event_setting(workspace_id, chat_gpt_ads_event_setting_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ads_event_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ads_event_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_event_setting_create_request** | [**ChatGPTAdsEventSettingCreateRequest**](ChatGPTAdsEventSettingCreateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **create_chatgpt_ads_pixel**
> Dict[str, object] create_chatgpt_ads_pixel(workspace_id, chat_gpt_ads_pixel_create_request)

Create Chatgpt Ads Pixel

Create a web pixel.

The response carries the only copy of its ids: the API has no endpoint to read
a pixel back, so the caller must show them.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_pixel_create_request import ChatGPTAdsPixelCreateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_pixel_create_request = flowhunt.ChatGPTAdsPixelCreateRequest() # ChatGPTAdsPixelCreateRequest | 

    try:
        # Create Chatgpt Ads Pixel
        api_response = api_instance.create_chatgpt_ads_pixel(workspace_id, chat_gpt_ads_pixel_create_request)
        print("The response of AmICitedChatGPTAdsApi->create_chatgpt_ads_pixel:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->create_chatgpt_ads_pixel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_pixel_create_request** | [**ChatGPTAdsPixelCreateRequest**](ChatGPTAdsPixelCreateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **get_ads_semantic_map**
> AdsSemanticMapResponse get_ads_semantic_map(workspace_id, domain_id)

Get Ads Semantic Map

Return the ad account's semantic map: hints, targeted pages, fan-out queries.

One document for the whole account. Each point carries its campaign and ad group,
so the dashboard, a campaign and an ad group all render from this single
projection — narrowing the view filters points rather than moving them.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.ads_semantic_map_response import AdsSemanticMapResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain whose prompts to plot

    try:
        # Get Ads Semantic Map
        api_response = api_instance.get_ads_semantic_map(workspace_id, domain_id)
        print("The response of AmICitedChatGPTAdsApi->get_ads_semantic_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_ads_semantic_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain whose prompts to plot | 

### Return type

[**AdsSemanticMapResponse**](AdsSemanticMapResponse.md)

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

# **get_ads_semantic_map_status**
> SemanticMapStatusResponse get_ads_semantic_map_status(workspace_id, domain_id)

Get Ads Semantic Map Status

Return only the map's generation status (a cheap poll while it builds).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.semantic_map_status_response import SemanticMapStatusResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain whose prompts to plot

    try:
        # Get Ads Semantic Map Status
        api_response = api_instance.get_ads_semantic_map_status(workspace_id, domain_id)
        print("The response of AmICitedChatGPTAdsApi->get_ads_semantic_map_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_ads_semantic_map_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain whose prompts to plot | 

### Return type

[**SemanticMapStatusResponse**](SemanticMapStatusResponse.md)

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

# **get_chatgpt_ads_bulk_job**
> Dict[str, object] get_chatgpt_ads_bulk_job(job_id, workspace_id)

Get Chatgpt Ads Bulk Job

Read a bulk job's status, for polling it to a terminal state.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    job_id = 'job_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Chatgpt Ads Bulk Job
        api_response = api_instance.get_chatgpt_ads_bulk_job(job_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->get_chatgpt_ads_bulk_job:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_chatgpt_ads_bulk_job: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **job_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

**Dict[str, object]**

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

# **get_chatgpt_ads_connection**
> ChatGPTAdsConnectionResponse get_chatgpt_ads_connection(workspace_id)

Get Chatgpt Ads Connection

Report whether ChatGPT Ads is connected, and which ad account.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_connection_response import ChatGPTAdsConnectionResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Chatgpt Ads Connection
        api_response = api_instance.get_chatgpt_ads_connection(workspace_id)
        print("The response of AmICitedChatGPTAdsApi->get_chatgpt_ads_connection:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_chatgpt_ads_connection: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ChatGPTAdsConnectionResponse**](ChatGPTAdsConnectionResponse.md)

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

# **get_chatgpt_ads_custom_audience**
> ChatGPTAdsCustomAudienceResponse get_chatgpt_ads_custom_audience(audience_id, workspace_id)

Get Chatgpt Ads Custom Audience

Read one custom audience.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_response import ChatGPTAdsCustomAudienceResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    audience_id = 'audience_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Chatgpt Ads Custom Audience
        api_response = api_instance.get_chatgpt_ads_custom_audience(audience_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->get_chatgpt_ads_custom_audience:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_chatgpt_ads_custom_audience: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ChatGPTAdsCustomAudienceResponse**](ChatGPTAdsCustomAudienceResponse.md)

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

# **get_chatgpt_ads_custom_audience_operation**
> ChatGPTAdsCustomAudienceOperationResponse get_chatgpt_ads_custom_audience_operation(audience_id, operation_id, workspace_id)

Get Chatgpt Ads Custom Audience Operation

Poll an audience membership operation.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_operation_response import ChatGPTAdsCustomAudienceOperationResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    audience_id = 'audience_id_example' # str | 
    operation_id = 'operation_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Chatgpt Ads Custom Audience Operation
        api_response = api_instance.get_chatgpt_ads_custom_audience_operation(audience_id, operation_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->get_chatgpt_ads_custom_audience_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_chatgpt_ads_custom_audience_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **str**|  | 
 **operation_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ChatGPTAdsCustomAudienceOperationResponse**](ChatGPTAdsCustomAudienceOperationResponse.md)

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

# **get_chatgpt_ads_entity**
> Dict[str, object] get_chatgpt_ads_entity(resource, resource_id, workspace_id)

Get Chatgpt Ads Entity

Read one campaign, ad group, or ad for its detail view.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    resource = 'resource_example' # str | 
    resource_id = 'resource_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Chatgpt Ads Entity
        api_response = api_instance.get_chatgpt_ads_entity(resource, resource_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->get_chatgpt_ads_entity:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->get_chatgpt_ads_entity: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource** | **str**|  | 
 **resource_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

**Dict[str, object]**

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

# **list_chatgpt_ad_groups**
> ChatGPTAdsEntitiesResponse list_chatgpt_ad_groups(campaign_id, workspace_id, limit=limit, after=after, before=before)

List Chatgpt Ad Groups

List a campaign's ad groups. The API requires the parent campaign id.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_entities_response import ChatGPTAdsEntitiesResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    campaign_id = 'campaign_id_example' # str | Campaign whose ad groups to list
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 56 # int | Rows per page (optional)
    after = 'after_example' # str | Cursor from a previous last_id (optional)
    before = 'before_example' # str | Cursor from a previous first_id (optional)

    try:
        # List Chatgpt Ad Groups
        api_response = api_instance.list_chatgpt_ad_groups(campaign_id, workspace_id, limit=limit, after=after, before=before)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ad_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ad_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **campaign_id** | **str**| Campaign whose ad groups to list | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**| Rows per page | [optional] 
 **after** | **str**| Cursor from a previous last_id | [optional] 
 **before** | **str**| Cursor from a previous first_id | [optional] 

### Return type

[**ChatGPTAdsEntitiesResponse**](ChatGPTAdsEntitiesResponse.md)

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

# **list_chatgpt_ads**
> ChatGPTAdsEntitiesResponse list_chatgpt_ads(ad_group_id, workspace_id, limit=limit, after=after, before=before)

List Chatgpt Ads

List an ad group's ads. The API requires the parent ad group id.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_entities_response import ChatGPTAdsEntitiesResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    ad_group_id = 'ad_group_id_example' # str | Ad group whose ads to list
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 56 # int | Rows per page (optional)
    after = 'after_example' # str | Cursor from a previous last_id (optional)
    before = 'before_example' # str | Cursor from a previous first_id (optional)

    try:
        # List Chatgpt Ads
        api_response = api_instance.list_chatgpt_ads(ad_group_id, workspace_id, limit=limit, after=after, before=before)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ads: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_group_id** | **str**| Ad group whose ads to list | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**| Rows per page | [optional] 
 **after** | **str**| Cursor from a previous last_id | [optional] 
 **before** | **str**| Cursor from a previous first_id | [optional] 

### Return type

[**ChatGPTAdsEntitiesResponse**](ChatGPTAdsEntitiesResponse.md)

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

# **list_chatgpt_ads_bulk_job_operations**
> Dict[str, object] list_chatgpt_ads_bulk_job_operations(job_id, workspace_id, limit=limit, after=after, before=before)

List Chatgpt Ads Bulk Job Operations

Per-operation results: what each one did, or why it did not.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    job_id = 'job_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 56 # int | Rows per page (optional)
    after = 'after_example' # str | Cursor from a previous last_id (optional)
    before = 'before_example' # str | Cursor from a previous first_id (optional)

    try:
        # List Chatgpt Ads Bulk Job Operations
        api_response = api_instance.list_chatgpt_ads_bulk_job_operations(job_id, workspace_id, limit=limit, after=after, before=before)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ads_bulk_job_operations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ads_bulk_job_operations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **job_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**| Rows per page | [optional] 
 **after** | **str**| Cursor from a previous last_id | [optional] 
 **before** | **str**| Cursor from a previous first_id | [optional] 

### Return type

**Dict[str, object]**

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

# **list_chatgpt_ads_campaigns**
> ChatGPTAdsCampaignsResponse list_chatgpt_ads_campaigns(workspace_id, limit=limit, after=after, before=before)

List Chatgpt Ads Campaigns

List campaigns, for the insights scope selector.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_campaigns_response import ChatGPTAdsCampaignsResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 56 # int | Rows per page (optional)
    after = 'after_example' # str | Cursor from a previous last_id (optional)
    before = 'before_example' # str | Cursor from a previous first_id (optional)

    try:
        # List Chatgpt Ads Campaigns
        api_response = api_instance.list_chatgpt_ads_campaigns(workspace_id, limit=limit, after=after, before=before)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ads_campaigns:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ads_campaigns: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**| Rows per page | [optional] 
 **after** | **str**| Cursor from a previous last_id | [optional] 
 **before** | **str**| Cursor from a previous first_id | [optional] 

### Return type

[**ChatGPTAdsCampaignsResponse**](ChatGPTAdsCampaignsResponse.md)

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

# **list_chatgpt_ads_custom_audiences**
> ChatGPTAdsCustomAudiencesResponse list_chatgpt_ads_custom_audiences(workspace_id, limit=limit, after=after, before=before, intended_use=intended_use, custom_audience_ids=custom_audience_ids, matched_count_granularity=matched_count_granularity)

List Chatgpt Ads Custom Audiences

List custom audiences, preserving repeated audience-id query parameters.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audiences_response import ChatGPTAdsCustomAudiencesResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 56 # int |  (optional)
    after = 'after_example' # str |  (optional)
    before = 'before_example' # str |  (optional)
    intended_use = 'intended_use_example' # str |  (optional)
    custom_audience_ids = ['custom_audience_ids_example'] # List[str] |  (optional)
    matched_count_granularity = 'matched_count_granularity_example' # str |  (optional)

    try:
        # List Chatgpt Ads Custom Audiences
        api_response = api_instance.list_chatgpt_ads_custom_audiences(workspace_id, limit=limit, after=after, before=before, intended_use=intended_use, custom_audience_ids=custom_audience_ids, matched_count_granularity=matched_count_granularity)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ads_custom_audiences:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ads_custom_audiences: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**|  | [optional] 
 **after** | **str**|  | [optional] 
 **before** | **str**|  | [optional] 
 **intended_use** | **str**|  | [optional] 
 **custom_audience_ids** | [**List[str]**](str.md)|  | [optional] 
 **matched_count_granularity** | **str**|  | [optional] 

### Return type

[**ChatGPTAdsCustomAudiencesResponse**](ChatGPTAdsCustomAudiencesResponse.md)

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

# **list_chatgpt_ads_event_settings**
> Dict[str, object] list_chatgpt_ads_event_settings(workspace_id, limit=limit, after=after, before=before)

List Chatgpt Ads Event Settings

List conversion event definitions, their sources and what references them.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    limit = 56 # int | Rows per page (optional)
    after = 'after_example' # str | Cursor from a previous last_id (optional)
    before = 'before_example' # str | Cursor from a previous first_id (optional)

    try:
        # List Chatgpt Ads Event Settings
        api_response = api_instance.list_chatgpt_ads_event_settings(workspace_id, limit=limit, after=after, before=before)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ads_event_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ads_event_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **limit** | **int**| Rows per page | [optional] 
 **after** | **str**| Cursor from a previous last_id | [optional] 
 **before** | **str**| Cursor from a previous first_id | [optional] 

### Return type

**Dict[str, object]**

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

# **list_chatgpt_ads_recent_pixel_events**
> Dict[str, object] list_chatgpt_ads_recent_pixel_events(pixel_id, workspace_id)

List Chatgpt Ads Recent Pixel Events

Read recent events received for a pixel.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    pixel_id = 'pixel_id_example' # str | Pixel whose recent events to inspect
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Chatgpt Ads Recent Pixel Events
        api_response = api_instance.list_chatgpt_ads_recent_pixel_events(pixel_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->list_chatgpt_ads_recent_pixel_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->list_chatgpt_ads_recent_pixel_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pixel_id** | **str**| Pixel whose recent events to inspect | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

**Dict[str, object]**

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

# **merge_chatgpt_ads_custom_audiences**
> ChatGPTAdsCustomAudienceResponse merge_chatgpt_ads_custom_audiences(workspace_id, chat_gpt_ads_custom_audience_merge_request)

Merge Chatgpt Ads Custom Audiences

Merge ready audiences into a new custom audience.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_merge_request import ChatGPTAdsCustomAudienceMergeRequest
from flowhunt.models.chat_gpt_ads_custom_audience_response import ChatGPTAdsCustomAudienceResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_custom_audience_merge_request = flowhunt.ChatGPTAdsCustomAudienceMergeRequest() # ChatGPTAdsCustomAudienceMergeRequest | 

    try:
        # Merge Chatgpt Ads Custom Audiences
        api_response = api_instance.merge_chatgpt_ads_custom_audiences(workspace_id, chat_gpt_ads_custom_audience_merge_request)
        print("The response of AmICitedChatGPTAdsApi->merge_chatgpt_ads_custom_audiences:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->merge_chatgpt_ads_custom_audiences: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_custom_audience_merge_request** | [**ChatGPTAdsCustomAudienceMergeRequest**](ChatGPTAdsCustomAudienceMergeRequest.md)|  | 

### Return type

[**ChatGPTAdsCustomAudienceResponse**](ChatGPTAdsCustomAudienceResponse.md)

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

# **preview_chatgpt_ad**
> ChatGPTAdsAdPreviewResponse preview_chatgpt_ad(ad_id, workspace_id)

Preview Chatgpt Ad

Create a 24-hour preview link without changing ad delivery.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_ad_preview_response import ChatGPTAdsAdPreviewResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    ad_id = 'ad_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Preview Chatgpt Ad
        api_response = api_instance.preview_chatgpt_ad(ad_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->preview_chatgpt_ad:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->preview_chatgpt_ad: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ChatGPTAdsAdPreviewResponse**](ChatGPTAdsAdPreviewResponse.md)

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

# **query_chatgpt_ads_conversion_insights**
> ChatGPTAdsConversionInsightsResponse query_chatgpt_ads_conversion_insights(workspace_id, chat_gpt_ads_conversion_insights_request)

Query Chatgpt Ads Conversion Insights

Read conversion-attribution insights.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_conversion_insights_request import ChatGPTAdsConversionInsightsRequest
from flowhunt.models.chat_gpt_ads_conversion_insights_response import ChatGPTAdsConversionInsightsResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_conversion_insights_request = flowhunt.ChatGPTAdsConversionInsightsRequest() # ChatGPTAdsConversionInsightsRequest | 

    try:
        # Query Chatgpt Ads Conversion Insights
        api_response = api_instance.query_chatgpt_ads_conversion_insights(workspace_id, chat_gpt_ads_conversion_insights_request)
        print("The response of AmICitedChatGPTAdsApi->query_chatgpt_ads_conversion_insights:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->query_chatgpt_ads_conversion_insights: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_conversion_insights_request** | [**ChatGPTAdsConversionInsightsRequest**](ChatGPTAdsConversionInsightsRequest.md)|  | 

### Return type

[**ChatGPTAdsConversionInsightsResponse**](ChatGPTAdsConversionInsightsResponse.md)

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

# **query_chatgpt_ads_insights**
> ChatGPTAdsInsightsResponse query_chatgpt_ads_insights(workspace_id, chat_gpt_ads_insights_request)

Query Chatgpt Ads Insights

Run an insights query.

POST rather than GET: the query carries repeated structured objects
(time_ranges, filters, sort) that are unwieldy and easy to mis-encode as
query strings.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_insights_request import ChatGPTAdsInsightsRequest
from flowhunt.models.chat_gpt_ads_insights_response import ChatGPTAdsInsightsResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_insights_request = flowhunt.ChatGPTAdsInsightsRequest() # ChatGPTAdsInsightsRequest | 

    try:
        # Query Chatgpt Ads Insights
        api_response = api_instance.query_chatgpt_ads_insights(workspace_id, chat_gpt_ads_insights_request)
        print("The response of AmICitedChatGPTAdsApi->query_chatgpt_ads_insights:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->query_chatgpt_ads_insights: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_insights_request** | [**ChatGPTAdsInsightsRequest**](ChatGPTAdsInsightsRequest.md)|  | 

### Return type

[**ChatGPTAdsInsightsResponse**](ChatGPTAdsInsightsResponse.md)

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

# **regenerate_ads_semantic_map**
> SemanticMapRegenerateResponse regenerate_ads_semantic_map(workspace_id, domain_id, ad_group_id=ad_group_id)

Regenerate Ads Semantic Map

Queue a rebuild of the ad account's semantic map (Celery, singleton).

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.semantic_map_regenerate_response import SemanticMapRegenerateResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | AmICited domain whose prompts to plot
    ad_group_id = 'ad_group_id_example' # str | Also vectorize this ad group's landing pages. Only its own screen plots page content, and a page costs ~300 embeddings, so this is opt-in. (optional)

    try:
        # Regenerate Ads Semantic Map
        api_response = api_instance.regenerate_ads_semantic_map(workspace_id, domain_id, ad_group_id=ad_group_id)
        print("The response of AmICitedChatGPTAdsApi->regenerate_ads_semantic_map:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->regenerate_ads_semantic_map: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| AmICited domain whose prompts to plot | 
 **ad_group_id** | **str**| Also vectorize this ad group&#39;s landing pages. Only its own screen plots page content, and a page costs ~300 embeddings, so this is opt-in. | [optional] 

### Return type

[**SemanticMapRegenerateResponse**](SemanticMapRegenerateResponse.md)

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

# **replace_chatgpt_ads_custom_audience_members**
> ChatGPTAdsCustomAudienceOperationResponse replace_chatgpt_ads_custom_audience_members(audience_id, workspace_id, chat_gpt_ads_custom_audience_replace_request)

Replace Chatgpt Ads Custom Audience Members

Replace every audience member from an uploaded identifier file.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_operation_response import ChatGPTAdsCustomAudienceOperationResponse
from flowhunt.models.chat_gpt_ads_custom_audience_replace_request import ChatGPTAdsCustomAudienceReplaceRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    audience_id = 'audience_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_custom_audience_replace_request = flowhunt.ChatGPTAdsCustomAudienceReplaceRequest() # ChatGPTAdsCustomAudienceReplaceRequest | 

    try:
        # Replace Chatgpt Ads Custom Audience Members
        api_response = api_instance.replace_chatgpt_ads_custom_audience_members(audience_id, workspace_id, chat_gpt_ads_custom_audience_replace_request)
        print("The response of AmICitedChatGPTAdsApi->replace_chatgpt_ads_custom_audience_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->replace_chatgpt_ads_custom_audience_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audience_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_custom_audience_replace_request** | [**ChatGPTAdsCustomAudienceReplaceRequest**](ChatGPTAdsCustomAudienceReplaceRequest.md)|  | 

### Return type

[**ChatGPTAdsCustomAudienceOperationResponse**](ChatGPTAdsCustomAudienceOperationResponse.md)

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

# **search_chatgpt_ads_locations**
> Dict[str, object] search_chatgpt_ads_locations(query, workspace_id)

Search Chatgpt Ads Locations

Search targetable locations for the campaign targeting picker.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    query = 'query_example' # str | Location name to search
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Search Chatgpt Ads Locations
        api_response = api_instance.search_chatgpt_ads_locations(query, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->search_chatgpt_ads_locations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->search_chatgpt_ads_locations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **str**| Location name to search | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

**Dict[str, object]**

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

# **send_chatgpt_ads_conversion_events**
> Dict[str, object] send_chatgpt_ads_conversion_events(workspace_id, chat_gpt_ads_conversion_events_request)

Send Chatgpt Ads Conversion Events

Send conversion events using the request's one-off Conversions API key.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_conversion_events_request import ChatGPTAdsConversionEventsRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_conversion_events_request = flowhunt.ChatGPTAdsConversionEventsRequest() # ChatGPTAdsConversionEventsRequest | 

    try:
        # Send Chatgpt Ads Conversion Events
        api_response = api_instance.send_chatgpt_ads_conversion_events(workspace_id, chat_gpt_ads_conversion_events_request)
        print("The response of AmICitedChatGPTAdsApi->send_chatgpt_ads_conversion_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->send_chatgpt_ads_conversion_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_conversion_events_request** | [**ChatGPTAdsConversionEventsRequest**](ChatGPTAdsConversionEventsRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **set_chatgpt_ads_entity_status**
> Dict[str, object] set_chatgpt_ads_entity_status(resource, resource_id, workspace_id, chat_gpt_ads_status_request)

Set Chatgpt Ads Entity Status

Activate, pause or archive one campaign, ad group or ad.

Declared before the entity read below so the two-segment GET route cannot
swallow this path.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_status_request import ChatGPTAdsStatusRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    resource = 'resource_example' # str | 
    resource_id = 'resource_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_status_request = flowhunt.ChatGPTAdsStatusRequest() # ChatGPTAdsStatusRequest | 

    try:
        # Set Chatgpt Ads Entity Status
        api_response = api_instance.set_chatgpt_ads_entity_status(resource, resource_id, workspace_id, chat_gpt_ads_status_request)
        print("The response of AmICitedChatGPTAdsApi->set_chatgpt_ads_entity_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->set_chatgpt_ads_entity_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource** | **str**|  | 
 **resource_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_status_request** | [**ChatGPTAdsStatusRequest**](ChatGPTAdsStatusRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **submit_chatgpt_ads_bulk_job**
> Dict[str, object] submit_chatgpt_ads_bulk_job(workspace_id, chat_gpt_ads_bulk_job_request)

Submit Chatgpt Ads Bulk Job

Submit a bulk mutation job, or dry-run it.

Dry run by default: a job that changes live advertising state has to ask.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_bulk_job_request import ChatGPTAdsBulkJobRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_bulk_job_request = flowhunt.ChatGPTAdsBulkJobRequest() # ChatGPTAdsBulkJobRequest | 

    try:
        # Submit Chatgpt Ads Bulk Job
        api_response = api_instance.submit_chatgpt_ads_bulk_job(workspace_id, chat_gpt_ads_bulk_job_request)
        print("The response of AmICitedChatGPTAdsApi->submit_chatgpt_ads_bulk_job:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->submit_chatgpt_ads_bulk_job: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_bulk_job_request** | [**ChatGPTAdsBulkJobRequest**](ChatGPTAdsBulkJobRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **suggest_chatgpt_ad_group_hints**
> ChatGPTAdsHintSuggestionsResponse suggest_chatgpt_ad_group_hints(ad_group_id, domain_id, workspace_id)

Suggest Chatgpt Ad Group Hints

Fan-out queries from the domain's tracked prompts, minus existing hints.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_hint_suggestions_response import ChatGPTAdsHintSuggestionsResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    ad_group_id = 'ad_group_id_example' # str | 
    domain_id = 'domain_id_example' # str | AmICited domain whose prompts to use
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Suggest Chatgpt Ad Group Hints
        api_response = api_instance.suggest_chatgpt_ad_group_hints(ad_group_id, domain_id, workspace_id)
        print("The response of AmICitedChatGPTAdsApi->suggest_chatgpt_ad_group_hints:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->suggest_chatgpt_ad_group_hints: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_group_id** | **str**|  | 
 **domain_id** | **str**| AmICited domain whose prompts to use | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**ChatGPTAdsHintSuggestionsResponse**](ChatGPTAdsHintSuggestionsResponse.md)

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

# **update_chatgpt_ad**
> Dict[str, object] update_chatgpt_ad(ad_id, workspace_id, chat_gpt_ads_ad_update_request)

Update Chatgpt Ad

Change an ad's name, or replace its creative.

A creative edit needs title, body and target URL together, keeps the current image
unless a new `image_url` is supplied, and returns the ad to review — so it stops
serving until it is approved again.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_ad_update_request import ChatGPTAdsAdUpdateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    ad_id = 'ad_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_ad_update_request = flowhunt.ChatGPTAdsAdUpdateRequest() # ChatGPTAdsAdUpdateRequest | 

    try:
        # Update Chatgpt Ad
        api_response = api_instance.update_chatgpt_ad(ad_id, workspace_id, chat_gpt_ads_ad_update_request)
        print("The response of AmICitedChatGPTAdsApi->update_chatgpt_ad:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->update_chatgpt_ad: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_ad_update_request** | [**ChatGPTAdsAdUpdateRequest**](ChatGPTAdsAdUpdateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **update_chatgpt_ad_group**
> Dict[str, object] update_chatgpt_ad_group(ad_group_id, workspace_id, chat_gpt_ads_ad_group_update_request)

Update Chatgpt Ad Group

Change an ad group's name, description, bid or context hints.

The bid needs both `billing_event_type` and `max_bid_micros`; the API rejects
either on its own. An ad group cannot be moved to another campaign.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_ad_group_update_request import ChatGPTAdsAdGroupUpdateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    ad_group_id = 'ad_group_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_ad_group_update_request = flowhunt.ChatGPTAdsAdGroupUpdateRequest() # ChatGPTAdsAdGroupUpdateRequest | 

    try:
        # Update Chatgpt Ad Group
        api_response = api_instance.update_chatgpt_ad_group(ad_group_id, workspace_id, chat_gpt_ads_ad_group_update_request)
        print("The response of AmICitedChatGPTAdsApi->update_chatgpt_ad_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->update_chatgpt_ad_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_group_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_ad_group_update_request** | [**ChatGPTAdsAdGroupUpdateRequest**](ChatGPTAdsAdGroupUpdateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **update_chatgpt_ad_group_context_hints**
> ChatGPTAdsEntitiesResponse update_chatgpt_ad_group_context_hints(ad_group_id, workspace_id, chat_gpt_ads_context_hints_request)

Update Chatgpt Ad Group Context Hints

Replace an ad group's context hints.

Changes targeting on live ads. The API replaces the whole array, so the body
is the complete desired list — adding, editing and removing are one call.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_context_hints_request import ChatGPTAdsContextHintsRequest
from flowhunt.models.chat_gpt_ads_entities_response import ChatGPTAdsEntitiesResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    ad_group_id = 'ad_group_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_context_hints_request = flowhunt.ChatGPTAdsContextHintsRequest() # ChatGPTAdsContextHintsRequest | 

    try:
        # Update Chatgpt Ad Group Context Hints
        api_response = api_instance.update_chatgpt_ad_group_context_hints(ad_group_id, workspace_id, chat_gpt_ads_context_hints_request)
        print("The response of AmICitedChatGPTAdsApi->update_chatgpt_ad_group_context_hints:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->update_chatgpt_ad_group_context_hints: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ad_group_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_context_hints_request** | [**ChatGPTAdsContextHintsRequest**](ChatGPTAdsContextHintsRequest.md)|  | 

### Return type

[**ChatGPTAdsEntitiesResponse**](ChatGPTAdsEntitiesResponse.md)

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

# **update_chatgpt_ads_campaign**
> Dict[str, object] update_chatgpt_ads_campaign(campaign_id, workspace_id, chat_gpt_ads_campaign_update_request)

Update Chatgpt Ads Campaign

Change a campaign's name, description, budget, schedule or targeting.

Only the fields present in the body are touched. Bidding type and product-feed
mode are fixed at creation — the API rejects both on update.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_campaign_update_request import ChatGPTAdsCampaignUpdateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    campaign_id = 'campaign_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_campaign_update_request = flowhunt.ChatGPTAdsCampaignUpdateRequest() # ChatGPTAdsCampaignUpdateRequest | 

    try:
        # Update Chatgpt Ads Campaign
        api_response = api_instance.update_chatgpt_ads_campaign(campaign_id, workspace_id, chat_gpt_ads_campaign_update_request)
        print("The response of AmICitedChatGPTAdsApi->update_chatgpt_ads_campaign:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->update_chatgpt_ads_campaign: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **campaign_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_campaign_update_request** | [**ChatGPTAdsCampaignUpdateRequest**](ChatGPTAdsCampaignUpdateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **update_chatgpt_ads_feed_products**
> Dict[str, object] update_chatgpt_ads_feed_products(feed_id, workspace_id, chat_gpt_ads_feed_products_update_request)

Update Chatgpt Ads Feed Products

Update product fields in an account feed.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_feed_products_update_request import ChatGPTAdsFeedProductsUpdateRequest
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    feed_id = 'feed_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    chat_gpt_ads_feed_products_update_request = flowhunt.ChatGPTAdsFeedProductsUpdateRequest() # ChatGPTAdsFeedProductsUpdateRequest | 

    try:
        # Update Chatgpt Ads Feed Products
        api_response = api_instance.update_chatgpt_ads_feed_products(feed_id, workspace_id, chat_gpt_ads_feed_products_update_request)
        print("The response of AmICitedChatGPTAdsApi->update_chatgpt_ads_feed_products:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->update_chatgpt_ads_feed_products: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feed_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **chat_gpt_ads_feed_products_update_request** | [**ChatGPTAdsFeedProductsUpdateRequest**](ChatGPTAdsFeedProductsUpdateRequest.md)|  | 

### Return type

**Dict[str, object]**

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

# **upload_chatgpt_ads_creative**
> Dict[str, object] upload_chatgpt_ads_creative(workspace_id, file)

Upload Chatgpt Ads Creative

Upload a creative image from the browser and return its `file_id`.

The multipart counterpart to passing an `image_url`: the file goes to the API from
here, because the key that signs the upload never reaches the browser. The returned
`file_id` is what an ad create or edit then references.

### Example

* Api Key Authentication (APIKeyHeader):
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    file = None # bytearray | Creative image: PNG, JPEG or WEBP

    try:
        # Upload Chatgpt Ads Creative
        api_response = api_instance.upload_chatgpt_ads_creative(workspace_id, file)
        print("The response of AmICitedChatGPTAdsApi->upload_chatgpt_ads_creative:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->upload_chatgpt_ads_creative: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **file** | **bytearray**| Creative image: PNG, JPEG or WEBP | 

### Return type

**Dict[str, object]**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_chatgpt_ads_custom_audience_file**
> ChatGPTAdsCustomAudienceUploadResponse upload_chatgpt_ads_custom_audience_file(workspace_id, file)

Upload Chatgpt Ads Custom Audience File

Upload audience identifiers and return the metadata needed by create.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.chat_gpt_ads_custom_audience_upload_response import ChatGPTAdsCustomAudienceUploadResponse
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
    api_instance = flowhunt.AmICitedChatGPTAdsApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    file = None # bytearray | Audience identifier file

    try:
        # Upload Chatgpt Ads Custom Audience File
        api_response = api_instance.upload_chatgpt_ads_custom_audience_file(workspace_id, file)
        print("The response of AmICitedChatGPTAdsApi->upload_chatgpt_ads_custom_audience_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedChatGPTAdsApi->upload_chatgpt_ads_custom_audience_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **file** | **bytearray**| Audience identifier file | 

### Return type

[**ChatGPTAdsCustomAudienceUploadResponse**](ChatGPTAdsCustomAudienceUploadResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

