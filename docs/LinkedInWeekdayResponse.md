# LinkedInWeekdayResponse

Carry ISO weekday delivery and conversion performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**rows** | [**List[LinkedInWeekdayRowResponse]**](LinkedInWeekdayRowResponse.md) |  | 
**totals** | [**LinkedInWeekdayTotalsResponse**](LinkedInWeekdayTotalsResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_weekday_response import LinkedInWeekdayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInWeekdayResponse from a JSON string
linked_in_weekday_response_instance = LinkedInWeekdayResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInWeekdayResponse.to_json())

# convert the object into a dict
linked_in_weekday_response_dict = linked_in_weekday_response_instance.to_dict()
# create an instance of LinkedInWeekdayResponse from a dict
linked_in_weekday_response_from_dict = LinkedInWeekdayResponse.from_dict(linked_in_weekday_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


