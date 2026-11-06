# LinkedInWeekdayRowResponse

Carry one ISO weekday's LinkedIn delivery and conversion totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekday** | **int** |  | 
**days_observed** | **int** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**spend_share** | **float** |  | 
**avg_daily_spend_micros** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_weekday_row_response import LinkedInWeekdayRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInWeekdayRowResponse from a JSON string
linked_in_weekday_row_response_instance = LinkedInWeekdayRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInWeekdayRowResponse.to_json())

# convert the object into a dict
linked_in_weekday_row_response_dict = linked_in_weekday_row_response_instance.to_dict()
# create an instance of LinkedInWeekdayRowResponse from a dict
linked_in_weekday_row_response_from_dict = LinkedInWeekdayRowResponse.from_dict(linked_in_weekday_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


