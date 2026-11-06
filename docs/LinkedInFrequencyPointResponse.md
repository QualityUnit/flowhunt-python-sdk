# LinkedInFrequencyPointResponse

Carry one rolling LinkedIn reach-window observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_end** | **date** |  | 
**impressions** | **int** |  | 
**reach** | **int** |  | 
**frequency** | **float** |  | 
**audience_penetration** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_frequency_point_response import LinkedInFrequencyPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFrequencyPointResponse from a JSON string
linked_in_frequency_point_response_instance = LinkedInFrequencyPointResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFrequencyPointResponse.to_json())

# convert the object into a dict
linked_in_frequency_point_response_dict = linked_in_frequency_point_response_instance.to_dict()
# create an instance of LinkedInFrequencyPointResponse from a dict
linked_in_frequency_point_response_from_dict = LinkedInFrequencyPointResponse.from_dict(linked_in_frequency_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


