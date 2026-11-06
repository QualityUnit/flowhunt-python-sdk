# LinkedInWeekdayTotalsResponse

Carry selected-window LinkedIn delivery totals across weekdays.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_weekday_totals_response import LinkedInWeekdayTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInWeekdayTotalsResponse from a JSON string
linked_in_weekday_totals_response_instance = LinkedInWeekdayTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInWeekdayTotalsResponse.to_json())

# convert the object into a dict
linked_in_weekday_totals_response_dict = linked_in_weekday_totals_response_instance.to_dict()
# create an instance of LinkedInWeekdayTotalsResponse from a dict
linked_in_weekday_totals_response_from_dict = LinkedInWeekdayTotalsResponse.from_dict(linked_in_weekday_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


