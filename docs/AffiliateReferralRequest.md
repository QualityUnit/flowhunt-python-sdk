# AffiliateReferralRequest

The affiliate identifiers a freshly created account came in with.  Both are attacker-controlled (a cookie and a query param off a public link), so they are length-capped here and treated as opaque strings from then on — stored and forwarded to Post Affiliate Pro as JSON, never interpolated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expected_user_id** | **str** | User identity captured with the browser&#39;s pending referral. Compared with the authenticated caller; never used as a target. | [optional] 
**pap_visitor_id** | **str** | PAPVisitorId cookie value set by the PAP click script. | [optional] 
**a_aid** | **str** | Affiliate id from the &#x60;a_aid&#x60; link param; the fallback when the click script was blocked or bypassed. | [optional] 

## Example

```python
from flowhunt.models.affiliate_referral_request import AffiliateReferralRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AffiliateReferralRequest from a JSON string
affiliate_referral_request_instance = AffiliateReferralRequest.from_json(json)
# print the JSON string representation of the object
print(AffiliateReferralRequest.to_json())

# convert the object into a dict
affiliate_referral_request_dict = affiliate_referral_request_instance.to_dict()
# create an instance of AffiliateReferralRequest from a dict
affiliate_referral_request_from_dict = AffiliateReferralRequest.from_dict(affiliate_referral_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


