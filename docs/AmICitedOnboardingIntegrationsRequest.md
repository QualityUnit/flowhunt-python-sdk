# AmICitedOnboardingIntegrationsRequest

Body for PATCH /v2/users/me/onboarding/amicited-integrations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integrations** | [**List[AmICitedOnboardingIntegration]**](AmICitedOnboardingIntegration.md) | Data sources the user ticked on the AmICited wizard&#39;s last step. An empty list is valid — the step is optional. Each source may appear at most once. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_onboarding_integrations_request import AmICitedOnboardingIntegrationsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedOnboardingIntegrationsRequest from a JSON string
am_i_cited_onboarding_integrations_request_instance = AmICitedOnboardingIntegrationsRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedOnboardingIntegrationsRequest.to_json())

# convert the object into a dict
am_i_cited_onboarding_integrations_request_dict = am_i_cited_onboarding_integrations_request_instance.to_dict()
# create an instance of AmICitedOnboardingIntegrationsRequest from a dict
am_i_cited_onboarding_integrations_request_from_dict = AmICitedOnboardingIntegrationsRequest.from_dict(am_i_cited_onboarding_integrations_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


