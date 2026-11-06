# LinkedInFrequencyAccountResponse

Carry the account-level frequency history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**series** | [**List[LinkedInFrequencyPointResponse]**](LinkedInFrequencyPointResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_frequency_account_response import LinkedInFrequencyAccountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFrequencyAccountResponse from a JSON string
linked_in_frequency_account_response_instance = LinkedInFrequencyAccountResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFrequencyAccountResponse.to_json())

# convert the object into a dict
linked_in_frequency_account_response_dict = linked_in_frequency_account_response_instance.to_dict()
# create an instance of LinkedInFrequencyAccountResponse from a dict
linked_in_frequency_account_response_from_dict = LinkedInFrequencyAccountResponse.from_dict(linked_in_frequency_account_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


