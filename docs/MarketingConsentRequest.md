# MarketingConsentRequest

Whether the signed-in user wants FlowHunt marketing email.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscribed** | **bool** |  | 

## Example

```python
from flowhunt.models.marketing_consent_request import MarketingConsentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MarketingConsentRequest from a JSON string
marketing_consent_request_instance = MarketingConsentRequest.from_json(json)
# print the JSON string representation of the object
print(MarketingConsentRequest.to_json())

# convert the object into a dict
marketing_consent_request_dict = marketing_consent_request_instance.to_dict()
# create an instance of MarketingConsentRequest from a dict
marketing_consent_request_from_dict = MarketingConsentRequest.from_dict(marketing_consent_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


