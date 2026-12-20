# flowhunt.AmICitedLinkExchangeApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**analyse_link_offer_source**](AmICitedLinkExchangeApi.md#analyse_link_offer_source) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/analyse-source | Analyse Link Offer Source
[**append_link_partner_domains**](AmICitedLinkExchangeApi.md#append_link_partner_domains) | **POST** /v2/amicited/link-partners/{partner_id}/offered-domains | Append Link Partner Domains
[**append_link_public_profile_domains**](AmICitedLinkExchangeApi.md#append_link_public_profile_domains) | **POST** /v2/amicited/link-partners/public-profile/offered-domains | Append Link Public Profile Domains
[**create_first_link_target**](AmICitedLinkExchangeApi.md#create_first_link_target) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets/first | Create First Link Target
[**create_link_partner**](AmICitedLinkExchangeApi.md#create_link_partner) | **POST** /v2/amicited/link-partners | Create Link Partner
[**create_link_public_profile**](AmICitedLinkExchangeApi.md#create_link_public_profile) | **POST** /v2/amicited/link-partners/public-profile | Create Link Public Profile
[**create_link_target**](AmICitedLinkExchangeApi.md#create_link_target) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets | Create Link Target
[**delete_link_partner**](AmICitedLinkExchangeApi.md#delete_link_partner) | **DELETE** /v2/amicited/link-partners/{partner_id} | Delete Link Partner
[**delete_link_partner_domain**](AmICitedLinkExchangeApi.md#delete_link_partner_domain) | **DELETE** /v2/amicited/link-partners/{partner_id}/offered-domains/{domain} | Delete Link Partner Domain
[**delete_link_public_profile**](AmICitedLinkExchangeApi.md#delete_link_public_profile) | **DELETE** /v2/amicited/link-partners/public-profile | Delete Link Public Profile
[**delete_link_target**](AmICitedLinkExchangeApi.md#delete_link_target) | **DELETE** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Delete Link Target
[**evaluate_link_offer**](AmICitedLinkExchangeApi.md#evaluate_link_offer) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/evaluate | Evaluate Link Offer
[**get_link_partner**](AmICitedLinkExchangeApi.md#get_link_partner) | **GET** /v2/amicited/link-partners/{partner_id} | Get Link Partner
[**get_link_public_profile**](AmICitedLinkExchangeApi.md#get_link_public_profile) | **GET** /v2/amicited/link-partners/public-profile | Get Link Public Profile
[**get_link_target_anchor_mix**](AmICitedLinkExchangeApi.md#get_link_target_anchor_mix) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/anchors | Get Link Target Anchor Mix
[**get_link_target_impact**](AmICitedLinkExchangeApi.md#get_link_target_impact) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/impact | Get Link Target Impact
[**list_link_partner_price_currencies**](AmICitedLinkExchangeApi.md#list_link_partner_price_currencies) | **GET** /v2/amicited/link-partners/currencies | List Link Partner Price Currencies
[**list_link_partners**](AmICitedLinkExchangeApi.md#list_link_partners) | **GET** /v2/amicited/link-partners | List Link Partners
[**list_link_targets**](AmICitedLinkExchangeApi.md#list_link_targets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets | List Link Targets
[**suggest_link_targets**](AmICitedLinkExchangeApi.md#suggest_link_targets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/target-candidates | Suggest Link Targets
[**update_link_partner**](AmICitedLinkExchangeApi.md#update_link_partner) | **PATCH** /v2/amicited/link-partners/{partner_id} | Update Link Partner
[**update_link_public_profile**](AmICitedLinkExchangeApi.md#update_link_public_profile) | **PATCH** /v2/amicited/link-partners/public-profile | Update Link Public Profile
[**update_link_target**](AmICitedLinkExchangeApi.md#update_link_target) | **PATCH** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Update Link Target


# **analyse_link_offer_source**
> LinkOfferAnalysisResponse analyse_link_offer_source(domain_id, workspace_id, link_offer_request)

Analyse Link Offer Source

Look up the offered page's ranking; costs credits unless cached.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_offer_analysis_response import LinkOfferAnalysisResponse
from flowhunt.models.link_offer_request import LinkOfferRequest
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_offer_request = flowhunt.LinkOfferRequest() # LinkOfferRequest | 

    try:
        # Analyse Link Offer Source
        api_response = api_instance.analyse_link_offer_source(domain_id, workspace_id, link_offer_request)
        print("The response of AmICitedLinkExchangeApi->analyse_link_offer_source:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->analyse_link_offer_source: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_offer_request** | [**LinkOfferRequest**](LinkOfferRequest.md)|  | 

### Return type

[**LinkOfferAnalysisResponse**](LinkOfferAnalysisResponse.md)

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

# **append_link_partner_domains**
> LinkPartnerSchema append_link_partner_domains(partner_id, workspace_id, link_partner_domains_append_request)

Append Link Partner Domains

Append offered domains without replacing the partner's existing list.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_domains_append_request import LinkPartnerDomainsAppendRequest
from flowhunt.models.link_partner_schema import LinkPartnerSchema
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    partner_id = 'partner_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_partner_domains_append_request = flowhunt.LinkPartnerDomainsAppendRequest() # LinkPartnerDomainsAppendRequest | 

    try:
        # Append Link Partner Domains
        api_response = api_instance.append_link_partner_domains(partner_id, workspace_id, link_partner_domains_append_request)
        print("The response of AmICitedLinkExchangeApi->append_link_partner_domains:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->append_link_partner_domains: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partner_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_partner_domains_append_request** | [**LinkPartnerDomainsAppendRequest**](LinkPartnerDomainsAppendRequest.md)|  | 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **append_link_public_profile_domains**
> LinkPartnerSchema append_link_public_profile_domains(workspace_id, link_partner_domains_append_request)

Append Link Public Profile Domains

Append domains to your public profile's offer.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_domains_append_request import LinkPartnerDomainsAppendRequest
from flowhunt.models.link_partner_schema import LinkPartnerSchema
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_partner_domains_append_request = flowhunt.LinkPartnerDomainsAppendRequest() # LinkPartnerDomainsAppendRequest | 

    try:
        # Append Link Public Profile Domains
        api_response = api_instance.append_link_public_profile_domains(workspace_id, link_partner_domains_append_request)
        print("The response of AmICitedLinkExchangeApi->append_link_public_profile_domains:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->append_link_public_profile_domains: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **link_partner_domains_append_request** | [**LinkPartnerDomainsAppendRequest**](LinkPartnerDomainsAppendRequest.md)|  | 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **create_first_link_target**
> LinkTargetSchema create_first_link_target(domain_id, workspace_id, link_target_create_request)

Create First Link Target

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_create_request import LinkTargetCreateRequest
from flowhunt.models.link_target_schema import LinkTargetSchema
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_target_create_request = flowhunt.LinkTargetCreateRequest() # LinkTargetCreateRequest | 

    try:
        # Create First Link Target
        api_response = api_instance.create_first_link_target(domain_id, workspace_id, link_target_create_request)
        print("The response of AmICitedLinkExchangeApi->create_first_link_target:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->create_first_link_target: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_target_create_request** | [**LinkTargetCreateRequest**](LinkTargetCreateRequest.md)|  | 

### Return type

[**LinkTargetSchema**](LinkTargetSchema.md)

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

# **create_link_partner**
> LinkPartnerSchema create_link_partner(workspace_id, link_partner_create_request)

Create Link Partner

Add a link partner.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_create_request import LinkPartnerCreateRequest
from flowhunt.models.link_partner_schema import LinkPartnerSchema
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_partner_create_request = flowhunt.LinkPartnerCreateRequest() # LinkPartnerCreateRequest | 

    try:
        # Create Link Partner
        api_response = api_instance.create_link_partner(workspace_id, link_partner_create_request)
        print("The response of AmICitedLinkExchangeApi->create_link_partner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->create_link_partner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **link_partner_create_request** | [**LinkPartnerCreateRequest**](LinkPartnerCreateRequest.md)|  | 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **create_link_public_profile**
> LinkPartnerSchema create_link_public_profile(workspace_id, link_public_profile_create_request)

Create Link Public Profile

Create your public profile, which every AmICited user can see.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_schema import LinkPartnerSchema
from flowhunt.models.link_public_profile_create_request import LinkPublicProfileCreateRequest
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_public_profile_create_request = flowhunt.LinkPublicProfileCreateRequest() # LinkPublicProfileCreateRequest | 

    try:
        # Create Link Public Profile
        api_response = api_instance.create_link_public_profile(workspace_id, link_public_profile_create_request)
        print("The response of AmICitedLinkExchangeApi->create_link_public_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->create_link_public_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **link_public_profile_create_request** | [**LinkPublicProfileCreateRequest**](LinkPublicProfileCreateRequest.md)|  | 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **create_link_target**
> LinkTargetSchema create_link_target(domain_id, workspace_id, link_target_create_request)

Create Link Target

Add a page of the domain to its priority list.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_create_request import LinkTargetCreateRequest
from flowhunt.models.link_target_schema import LinkTargetSchema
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_target_create_request = flowhunt.LinkTargetCreateRequest() # LinkTargetCreateRequest | 

    try:
        # Create Link Target
        api_response = api_instance.create_link_target(domain_id, workspace_id, link_target_create_request)
        print("The response of AmICitedLinkExchangeApi->create_link_target:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->create_link_target: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_target_create_request** | [**LinkTargetCreateRequest**](LinkTargetCreateRequest.md)|  | 

### Return type

[**LinkTargetSchema**](LinkTargetSchema.md)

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

# **delete_link_partner**
> Completed delete_link_partner(partner_id, workspace_id)

Delete Link Partner

Delete a link partner; their backlinks stay monitored.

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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    partner_id = 'partner_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Link Partner
        api_response = api_instance.delete_link_partner(partner_id, workspace_id)
        print("The response of AmICitedLinkExchangeApi->delete_link_partner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->delete_link_partner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partner_id** | **str**|  | 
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

# **delete_link_partner_domain**
> Completed delete_link_partner_domain(partner_id, domain, workspace_id, is_public=is_public)

Delete Link Partner Domain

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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    partner_id = 'partner_id_example' # str | 
    domain = 'domain_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    is_public = False # bool | Delete from your own public profile (optional) (default to False)

    try:
        # Delete Link Partner Domain
        api_response = api_instance.delete_link_partner_domain(partner_id, domain, workspace_id, is_public=is_public)
        print("The response of AmICitedLinkExchangeApi->delete_link_partner_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->delete_link_partner_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partner_id** | **str**|  | 
 **domain** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **is_public** | **bool**| Delete from your own public profile | [optional] [default to False]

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

# **delete_link_public_profile**
> Completed delete_link_public_profile(workspace_id)

Delete Link Public Profile

Delete your public profile.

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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Link Public Profile
        api_response = api_instance.delete_link_public_profile(workspace_id)
        print("The response of AmICitedLinkExchangeApi->delete_link_public_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->delete_link_public_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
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

# **delete_link_target**
> Completed delete_link_target(domain_id, target_id, workspace_id)

Delete Link Target

Remove a page from the priority list; its backlinks stay monitored.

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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    target_id = 'target_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Delete Link Target
        api_response = api_instance.delete_link_target(domain_id, target_id, workspace_id)
        print("The response of AmICitedLinkExchangeApi->delete_link_target:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->delete_link_target: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **target_id** | **str**|  | 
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

# **evaluate_link_offer**
> LinkOfferEvaluationResponse evaluate_link_offer(domain_id, workspace_id, link_offer_request)

Evaluate Link Offer

Rank the domain's priority pages for a link from the offered page.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_offer_evaluation_response import LinkOfferEvaluationResponse
from flowhunt.models.link_offer_request import LinkOfferRequest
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_offer_request = flowhunt.LinkOfferRequest() # LinkOfferRequest | 

    try:
        # Evaluate Link Offer
        api_response = api_instance.evaluate_link_offer(domain_id, workspace_id, link_offer_request)
        print("The response of AmICitedLinkExchangeApi->evaluate_link_offer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->evaluate_link_offer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_offer_request** | [**LinkOfferRequest**](LinkOfferRequest.md)|  | 

### Return type

[**LinkOfferEvaluationResponse**](LinkOfferEvaluationResponse.md)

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

# **get_link_partner**
> LinkPartnerSchema get_link_partner(partner_id, workspace_id, domain_id=domain_id)

Get Link Partner

Return one link partner with offered-domain metrics.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_schema import LinkPartnerSchema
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    partner_id = 'partner_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Owned domain used for incoming and outgoing link counts (optional)

    try:
        # Get Link Partner
        api_response = api_instance.get_link_partner(partner_id, workspace_id, domain_id=domain_id)
        print("The response of AmICitedLinkExchangeApi->get_link_partner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->get_link_partner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partner_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Owned domain used for incoming and outgoing link counts | [optional] 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **get_link_public_profile**
> LinkPublicProfileResponse get_link_public_profile(workspace_id)

Get Link Public Profile

Return your public link exchange profile, or null before you create it.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_public_profile_response import LinkPublicProfileResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Link Public Profile
        api_response = api_instance.get_link_public_profile(workspace_id)
        print("The response of AmICitedLinkExchangeApi->get_link_public_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->get_link_public_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkPublicProfileResponse**](LinkPublicProfileResponse.md)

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

# **get_link_target_anchor_mix**
> LinkTargetAnchorMixResponse get_link_target_anchor_mix(domain_id, target_id, workspace_id)

Get Link Target Anchor Mix

Return the anchor mix of a priority page and the next anchor to ask for.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_anchor_mix_response import LinkTargetAnchorMixResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    target_id = 'target_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Get Link Target Anchor Mix
        api_response = api_instance.get_link_target_anchor_mix(domain_id, target_id, workspace_id)
        print("The response of AmICitedLinkExchangeApi->get_link_target_anchor_mix:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->get_link_target_anchor_mix: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **target_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkTargetAnchorMixResponse**](LinkTargetAnchorMixResponse.md)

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

# **get_link_target_impact**
> LinkTargetImpactResponse get_link_target_impact(domain_id, target_id, workspace_id, days=days)

Get Link Target Impact

Return a priority page's traffic and position beside its live links.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_impact_response import LinkTargetImpactResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    target_id = 'target_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    days = 180 # int | Days back from today (optional) (default to 180)

    try:
        # Get Link Target Impact
        api_response = api_instance.get_link_target_impact(domain_id, target_id, workspace_id, days=days)
        print("The response of AmICitedLinkExchangeApi->get_link_target_impact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->get_link_target_impact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **target_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **days** | **int**| Days back from today | [optional] [default to 180]

### Return type

[**LinkTargetImpactResponse**](LinkTargetImpactResponse.md)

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

# **list_link_partner_price_currencies**
> LinkPartnerCurrenciesResponse list_link_partner_price_currencies(workspace_id)

List Link Partner Price Currencies

Return the currencies a domain price may be quoted in.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_currencies_response import LinkPartnerCurrenciesResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Link Partner Price Currencies
        api_response = api_instance.list_link_partner_price_currencies(workspace_id)
        print("The response of AmICitedLinkExchangeApi->list_link_partner_price_currencies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->list_link_partner_price_currencies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkPartnerCurrenciesResponse**](LinkPartnerCurrenciesResponse.md)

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

# **list_link_partners**
> LinkPartnerListResponse list_link_partners(workspace_id, domain_id=domain_id)

List Link Partners

Return every link partner with how many links they supplied.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_list_response import LinkPartnerListResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    domain_id = 'domain_id_example' # str | Owned domain used for incoming and outgoing link counts (optional)

    try:
        # List Link Partners
        api_response = api_instance.list_link_partners(workspace_id, domain_id=domain_id)
        print("The response of AmICitedLinkExchangeApi->list_link_partners:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->list_link_partners: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **domain_id** | **str**| Owned domain used for incoming and outgoing link counts | [optional] 

### Return type

[**LinkPartnerListResponse**](LinkPartnerListResponse.md)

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

# **list_link_targets**
> LinkTargetListResponse list_link_targets(domain_id, workspace_id)

List Link Targets

Return the domain's priority pages with their link counts.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_list_response import LinkTargetListResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # List Link Targets
        api_response = api_instance.list_link_targets(domain_id, workspace_id)
        print("The response of AmICitedLinkExchangeApi->list_link_targets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->list_link_targets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkTargetListResponse**](LinkTargetListResponse.md)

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

# **suggest_link_targets**
> LinkTargetCandidatesResponse suggest_link_targets(domain_id, workspace_id)

Suggest Link Targets

Propose pages close to page one that could become priority pages.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_candidates_response import LinkTargetCandidatesResponse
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope

    try:
        # Suggest Link Targets
        api_response = api_instance.suggest_link_targets(domain_id, workspace_id)
        print("The response of AmICitedLinkExchangeApi->suggest_link_targets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->suggest_link_targets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 

### Return type

[**LinkTargetCandidatesResponse**](LinkTargetCandidatesResponse.md)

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

# **update_link_partner**
> LinkPartnerSchema update_link_partner(partner_id, workspace_id, link_partner_update_request)

Update Link Partner

Change a link partner's details.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_schema import LinkPartnerSchema
from flowhunt.models.link_partner_update_request import LinkPartnerUpdateRequest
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    partner_id = 'partner_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_partner_update_request = flowhunt.LinkPartnerUpdateRequest() # LinkPartnerUpdateRequest | 

    try:
        # Update Link Partner
        api_response = api_instance.update_link_partner(partner_id, workspace_id, link_partner_update_request)
        print("The response of AmICitedLinkExchangeApi->update_link_partner:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->update_link_partner: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **partner_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_partner_update_request** | [**LinkPartnerUpdateRequest**](LinkPartnerUpdateRequest.md)|  | 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **update_link_public_profile**
> LinkPartnerSchema update_link_public_profile(workspace_id, link_partner_update_request)

Update Link Public Profile

Change your public profile's details, domains, prices or visibility.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_partner_schema import LinkPartnerSchema
from flowhunt.models.link_partner_update_request import LinkPartnerUpdateRequest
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_partner_update_request = flowhunt.LinkPartnerUpdateRequest() # LinkPartnerUpdateRequest | 

    try:
        # Update Link Public Profile
        api_response = api_instance.update_link_public_profile(workspace_id, link_partner_update_request)
        print("The response of AmICitedLinkExchangeApi->update_link_public_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->update_link_public_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| Workspace scope | 
 **link_partner_update_request** | [**LinkPartnerUpdateRequest**](LinkPartnerUpdateRequest.md)|  | 

### Return type

[**LinkPartnerSchema**](LinkPartnerSchema.md)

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

# **update_link_target**
> LinkTargetSchema update_link_target(domain_id, target_id, workspace_id, link_target_update_request)

Update Link Target

Change a priority page's priority, target, monthly limit or note.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.link_target_schema import LinkTargetSchema
from flowhunt.models.link_target_update_request import LinkTargetUpdateRequest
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
    api_instance = flowhunt.AmICitedLinkExchangeApi(api_client)
    domain_id = 'domain_id_example' # str | 
    target_id = 'target_id_example' # str | 
    workspace_id = 'workspace_id_example' # str | Workspace scope
    link_target_update_request = flowhunt.LinkTargetUpdateRequest() # LinkTargetUpdateRequest | 

    try:
        # Update Link Target
        api_response = api_instance.update_link_target(domain_id, target_id, workspace_id, link_target_update_request)
        print("The response of AmICitedLinkExchangeApi->update_link_target:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AmICitedLinkExchangeApi->update_link_target: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **str**|  | 
 **target_id** | **str**|  | 
 **workspace_id** | **str**| Workspace scope | 
 **link_target_update_request** | [**LinkTargetUpdateRequest**](LinkTargetUpdateRequest.md)|  | 

### Return type

[**LinkTargetSchema**](LinkTargetSchema.md)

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

