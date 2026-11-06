# MarketingConsentResponse

Whether the signed-in user receives FlowHunt marketing email.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscribed** | **bool** |  | 

## Example

```python
from flowhunt.models.marketing_consent_response import MarketingConsentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MarketingConsentResponse from a JSON string
marketing_consent_response_instance = MarketingConsentResponse.from_json(json)
# print the JSON string representation of the object
print(MarketingConsentResponse.to_json())

# convert the object into a dict
marketing_consent_response_dict = marketing_consent_response_instance.to_dict()
# create an instance of MarketingConsentResponse from a dict
marketing_consent_response_from_dict = MarketingConsentResponse.from_dict(marketing_consent_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


