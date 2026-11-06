# LinkedInPacingResponse

Carry selected-window monthly LinkedIn spend pace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**months** | [**List[LinkedInPacingMonthResponse]**](LinkedInPacingMonthResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_pacing_response import LinkedInPacingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInPacingResponse from a JSON string
linked_in_pacing_response_instance = LinkedInPacingResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInPacingResponse.to_json())

# convert the object into a dict
linked_in_pacing_response_dict = linked_in_pacing_response_instance.to_dict()
# create an instance of LinkedInPacingResponse from a dict
linked_in_pacing_response_from_dict = LinkedInPacingResponse.from_dict(linked_in_pacing_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


