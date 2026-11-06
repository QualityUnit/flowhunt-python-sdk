# LinkedInMoversResponse

Carry campaign-group changes between current and previous windows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**current_window** | [**LinkedInReportWindowResponse**](LinkedInReportWindowResponse.md) |  | 
**previous_window** | [**LinkedInReportWindowResponse**](LinkedInReportWindowResponse.md) |  | 
**rows** | [**List[LinkedInMoversRowResponse]**](LinkedInMoversRowResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_movers_response import LinkedInMoversResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInMoversResponse from a JSON string
linked_in_movers_response_instance = LinkedInMoversResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInMoversResponse.to_json())

# convert the object into a dict
linked_in_movers_response_dict = linked_in_movers_response_instance.to_dict()
# create an instance of LinkedInMoversResponse from a dict
linked_in_movers_response_from_dict = LinkedInMoversResponse.from_dict(linked_in_movers_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


