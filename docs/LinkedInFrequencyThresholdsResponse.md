# LinkedInFrequencyThresholdsResponse

Carry frequency signal boundaries scaled to the selected window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**low** | **float** |  | 
**high** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_frequency_thresholds_response import LinkedInFrequencyThresholdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFrequencyThresholdsResponse from a JSON string
linked_in_frequency_thresholds_response_instance = LinkedInFrequencyThresholdsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFrequencyThresholdsResponse.to_json())

# convert the object into a dict
linked_in_frequency_thresholds_response_dict = linked_in_frequency_thresholds_response_instance.to_dict()
# create an instance of LinkedInFrequencyThresholdsResponse from a dict
linked_in_frequency_thresholds_response_from_dict = LinkedInFrequencyThresholdsResponse.from_dict(linked_in_frequency_thresholds_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


