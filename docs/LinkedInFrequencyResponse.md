# LinkedInFrequencyResponse

Carry rolling account and campaign-group LinkedIn frequency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**window_days** | **int** |  | 
**account** | [**LinkedInFrequencyAccountResponse**](LinkedInFrequencyAccountResponse.md) |  | 
**groups** | [**List[LinkedInFrequencyGroupResponse]**](LinkedInFrequencyGroupResponse.md) |  | 
**thresholds** | [**LinkedInFrequencyThresholdsResponse**](LinkedInFrequencyThresholdsResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_frequency_response import LinkedInFrequencyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFrequencyResponse from a JSON string
linked_in_frequency_response_instance = LinkedInFrequencyResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFrequencyResponse.to_json())

# convert the object into a dict
linked_in_frequency_response_dict = linked_in_frequency_response_instance.to_dict()
# create an instance of LinkedInFrequencyResponse from a dict
linked_in_frequency_response_from_dict = LinkedInFrequencyResponse.from_dict(linked_in_frequency_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


