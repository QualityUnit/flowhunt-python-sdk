# flowhunt.MeApi

All URIs are relative to *https://api.flowhunt.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**complete_user_onboarding**](MeApi.md#complete_user_onboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding
[**get_user_onboarding**](MeApi.md#get_user_onboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding
[**record_affiliate_referral**](MeApi.md#record_affiliate_referral) | **POST** /v2/users/me/signup-source | Record Affiliate Referral
[**report_client_error**](MeApi.md#report_client_error) | **POST** /v2/users/me/client-errors | Report Client Error
[**save_aistudio_onboarding_setup**](MeApi.md#save_aistudio_onboarding_setup) | **PATCH** /v2/users/me/onboarding/aistudio-setup | Save Aistudio Onboarding Setup
[**save_amicited_onboarding_integrations**](MeApi.md#save_amicited_onboarding_integrations) | **PATCH** /v2/users/me/onboarding/amicited-integrations | Save Amicited Onboarding Integrations
[**save_onboarding_profile**](MeApi.md#save_onboarding_profile) | **PATCH** /v2/users/me/onboarding/profile | Save Onboarding Profile


# **complete_user_onboarding**
> OnboardingStateResponse complete_user_onboarding(complete_onboarding_request)

Complete User Onboarding

Mark onboarding complete with the user's selected primary goal.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.complete_onboarding_request import CompleteOnboardingRequest
from flowhunt.models.onboarding_state_response import OnboardingStateResponse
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
    api_instance = flowhunt.MeApi(api_client)
    complete_onboarding_request = flowhunt.CompleteOnboardingRequest() # CompleteOnboardingRequest | 

    try:
        # Complete User Onboarding
        api_response = api_instance.complete_user_onboarding(complete_onboarding_request)
        print("The response of MeApi->complete_user_onboarding:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MeApi->complete_user_onboarding: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **complete_onboarding_request** | [**CompleteOnboardingRequest**](CompleteOnboardingRequest.md)|  | 

### Return type

[**OnboardingStateResponse**](OnboardingStateResponse.md)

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

# **get_user_onboarding**
> OnboardingStateResponse get_user_onboarding()

Get User Onboarding

Return the current user's onboarding state.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.onboarding_state_response import OnboardingStateResponse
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
    api_instance = flowhunt.MeApi(api_client)

    try:
        # Get User Onboarding
        api_response = api_instance.get_user_onboarding()
        print("The response of MeApi->get_user_onboarding:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MeApi->get_user_onboarding: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**OnboardingStateResponse**](OnboardingStateResponse.md)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **record_affiliate_referral**
> record_affiliate_referral(affiliate_referral_request)

Record Affiliate Referral

Record the caller's signup source and any affiliate referral.

The first report within the signup window claims the source, even if it is
empty. An expected-user mismatch returns 409 without recording either.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.affiliate_referral_request import AffiliateReferralRequest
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
    api_instance = flowhunt.MeApi(api_client)
    affiliate_referral_request = flowhunt.AffiliateReferralRequest() # AffiliateReferralRequest | 

    try:
        # Record Affiliate Referral
        api_instance.record_affiliate_referral(affiliate_referral_request)
    except Exception as e:
        print("Exception when calling MeApi->record_affiliate_referral: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_referral_request** | [**AffiliateReferralRequest**](AffiliateReferralRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **report_client_error**
> report_client_error(client_error_report)

Report Client Error

Record a frontend crash for diagnosis; nothing is stored.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.client_error_report import ClientErrorReport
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
    api_instance = flowhunt.MeApi(api_client)
    client_error_report = flowhunt.ClientErrorReport() # ClientErrorReport | 

    try:
        # Report Client Error
        api_instance.report_client_error(client_error_report)
    except Exception as e:
        print("Exception when calling MeApi->report_client_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_error_report** | [**ClientErrorReport**](ClientErrorReport.md)|  | 

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **save_aistudio_onboarding_setup**
> OnboardingStateResponse save_aistudio_onboarding_setup(ai_studio_onboarding_setup_request)

Save Aistudio Onboarding Setup

Record the AI Studio wizard's answers and mark that wizard finished.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.ai_studio_onboarding_setup_request import AIStudioOnboardingSetupRequest
from flowhunt.models.onboarding_state_response import OnboardingStateResponse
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
    api_instance = flowhunt.MeApi(api_client)
    ai_studio_onboarding_setup_request = flowhunt.AIStudioOnboardingSetupRequest() # AIStudioOnboardingSetupRequest | 

    try:
        # Save Aistudio Onboarding Setup
        api_response = api_instance.save_aistudio_onboarding_setup(ai_studio_onboarding_setup_request)
        print("The response of MeApi->save_aistudio_onboarding_setup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MeApi->save_aistudio_onboarding_setup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ai_studio_onboarding_setup_request** | [**AIStudioOnboardingSetupRequest**](AIStudioOnboardingSetupRequest.md)|  | 

### Return type

[**OnboardingStateResponse**](OnboardingStateResponse.md)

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

# **save_amicited_onboarding_integrations**
> OnboardingStateResponse save_amicited_onboarding_integrations(am_i_cited_onboarding_integrations_request)

Save Amicited Onboarding Integrations

Record the integrations the user picked on the AmICited wizard.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.am_i_cited_onboarding_integrations_request import AmICitedOnboardingIntegrationsRequest
from flowhunt.models.onboarding_state_response import OnboardingStateResponse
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
    api_instance = flowhunt.MeApi(api_client)
    am_i_cited_onboarding_integrations_request = flowhunt.AmICitedOnboardingIntegrationsRequest() # AmICitedOnboardingIntegrationsRequest | 

    try:
        # Save Amicited Onboarding Integrations
        api_response = api_instance.save_amicited_onboarding_integrations(am_i_cited_onboarding_integrations_request)
        print("The response of MeApi->save_amicited_onboarding_integrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MeApi->save_amicited_onboarding_integrations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **am_i_cited_onboarding_integrations_request** | [**AmICitedOnboardingIntegrationsRequest**](AmICitedOnboardingIntegrationsRequest.md)|  | 

### Return type

[**OnboardingStateResponse**](OnboardingStateResponse.md)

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

# **save_onboarding_profile**
> OnboardingStateResponse save_onboarding_profile(onboarding_profile_request)

Save Onboarding Profile

Record the optional phone number and "how did you find us" answer.

### Example

* Api Key Authentication (APIKeyHeader):
* Bearer Authentication (HTTPBearer):

```python
import flowhunt
from flowhunt.models.onboarding_profile_request import OnboardingProfileRequest
from flowhunt.models.onboarding_state_response import OnboardingStateResponse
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
    api_instance = flowhunt.MeApi(api_client)
    onboarding_profile_request = flowhunt.OnboardingProfileRequest() # OnboardingProfileRequest | 

    try:
        # Save Onboarding Profile
        api_response = api_instance.save_onboarding_profile(onboarding_profile_request)
        print("The response of MeApi->save_onboarding_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MeApi->save_onboarding_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **onboarding_profile_request** | [**OnboardingProfileRequest**](OnboardingProfileRequest.md)|  | 

### Return type

[**OnboardingStateResponse**](OnboardingStateResponse.md)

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

