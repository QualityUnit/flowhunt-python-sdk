# LinkedInFrequencyGroupResponse

Carry one campaign group's frequency history and latest signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**latest** | [**LinkedInFrequencyPointResponse**](LinkedInFrequencyPointResponse.md) |  | 
**series** | [**List[LinkedInFrequencyPointResponse]**](LinkedInFrequencyPointResponse.md) |  | 
**signal** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_frequency_group_response import LinkedInFrequencyGroupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFrequencyGroupResponse from a JSON string
linked_in_frequency_group_response_instance = LinkedInFrequencyGroupResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFrequencyGroupResponse.to_json())

# convert the object into a dict
linked_in_frequency_group_response_dict = linked_in_frequency_group_response_instance.to_dict()
# create an instance of LinkedInFrequencyGroupResponse from a dict
linked_in_frequency_group_response_from_dict = LinkedInFrequencyGroupResponse.from_dict(linked_in_frequency_group_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


