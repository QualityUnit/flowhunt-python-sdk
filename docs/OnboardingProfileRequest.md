# OnboardingProfileRequest

Body for PATCH /v2/users/me/onboarding/profile.  Both fields are optional and replace the stored values: omitting one (or sending null) clears it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**phone_number** | **str** | Optional phone number: digits, spaces and -()./ with an optional leading +, 6 to 15 digits. Blank clears it. | [optional] 
**acquisition_channel** | [**AcquisitionChannel**](AcquisitionChannel.md) | Optional answer to \&quot;How did you find us?\&quot;: X, I (Instagram), G (Google), A (AI search), R (recommendation) or O (other). | [optional] 
**acquisition_channel_other** | **str** | Free-text answer, required (1 to 30 characters) when acquisition_channel is O and dropped for any other channel. | [optional] 

## Example

```python
from flowhunt.models.onboarding_profile_request import OnboardingProfileRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OnboardingProfileRequest from a JSON string
onboarding_profile_request_instance = OnboardingProfileRequest.from_json(json)
# print the JSON string representation of the object
print(OnboardingProfileRequest.to_json())

# convert the object into a dict
onboarding_profile_request_dict = onboarding_profile_request_instance.to_dict()
# create an instance of OnboardingProfileRequest from a dict
onboarding_profile_request_from_dict = OnboardingProfileRequest.from_dict(onboarding_profile_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


