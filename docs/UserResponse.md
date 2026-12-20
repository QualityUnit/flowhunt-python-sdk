# UserResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | User ID | 
**email** | **str** | Email of the user | 
**username** | **str** | Name of the user | 
**is_active** | **bool** | User is active or not | [optional] 
**avatar_url** | **str** | URL of the user&#39;s avatar | [optional] 
**api_key_workspace_id** | **str** | Workspace ID of the API Key | [optional] 
**product_plans** | [**Dict[str, SubscriptionPlan]**](SubscriptionPlan.md) | Product plans of the user | [optional] 
**billing_provider** | [**BillingProvider**](BillingProvider.md) | Billing provider for the user (S for Stripe, H for Shopify) | [optional] 
**billing_business_id** | **str** | Optional OIN / Business ID printed on the user&#39;s Stripe invoices. Part of the user object; edited via PUT /v2/users/me/settings (issue #7173). | [optional] 
**billing_tax_id** | **str** | Optional non-VAT Tax ID printed on the user&#39;s Stripe invoices. Part of the user object; edited via PUT /v2/users/me/settings (issue #7173). | [optional] 
**sudoer** | **bool** | Whether the user has superuser privileges | [optional] [default to False]
**onboarding** | [**OnboardingStateResponse**](OnboardingStateResponse.md) | Current onboarding state from user settings; frontend redirects to /welcome when completed is false. | [optional] 
**account_just_created** | **bool** | True on the FIRST /v2/auth/me response after account creation, false thereafter. The frontend uses this one-shot flag to fire the Trial_sign_up GTM dataLayer event exactly once per account across concurrent tabs, reloads and devices (issue #6983). Always false for internal email domains configured via TRIAL_SIGN_UP_INTERNAL_EMAIL_DOMAINS. | [optional] [default to False]
**white_label_end_user** | **bool** | True when the user has no workspace of their own and only belongs to white label workspaces as a maintainer or guest. They cannot create workspaces; the frontend hides the create-workspace controls. | [optional] [default to False]
**affiliate_referral_eligible** | **bool** | Short-lived hint that signup referral attribution may still be submitted. The referral endpoint independently enforces the window. | [optional] [default to False]

## Example

```python
from flowhunt.models.user_response import UserResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UserResponse from a JSON string
user_response_instance = UserResponse.from_json(json)
# print the JSON string representation of the object
print(UserResponse.to_json())

# convert the object into a dict
user_response_dict = user_response_instance.to_dict()
# create an instance of UserResponse from a dict
user_response_from_dict = UserResponse.from_dict(user_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


