# AIStudioOnboardingSetupRequest

Body for PATCH /v2/users/me/onboarding/aistudio-setup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integrations** | [**List[AIStudioOnboardingIntegration]**](AIStudioOnboardingIntegration.md) | Systems the user asked their chatbot to reach, ticked on the AI Studio wizard&#39;s tech-stack step. An empty list is valid — the step is optional. Each system may appear at most once. | [optional] 

## Example

```python
from flowhunt.models.ai_studio_onboarding_setup_request import AIStudioOnboardingSetupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioOnboardingSetupRequest from a JSON string
ai_studio_onboarding_setup_request_instance = AIStudioOnboardingSetupRequest.from_json(json)
# print the JSON string representation of the object
print(AIStudioOnboardingSetupRequest.to_json())

# convert the object into a dict
ai_studio_onboarding_setup_request_dict = ai_studio_onboarding_setup_request_instance.to_dict()
# create an instance of AIStudioOnboardingSetupRequest from a dict
ai_studio_onboarding_setup_request_from_dict = AIStudioOnboardingSetupRequest.from_dict(ai_studio_onboarding_setup_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


