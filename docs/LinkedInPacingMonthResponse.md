# LinkedInPacingMonthResponse

Carry one month's LinkedIn spend pace and projection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**days_with_spend** | **int** |  | 
**days_in_month** | **int** |  | 
**is_current** | **bool** |  | 
**avg_daily_spend_micros** | **float** |  | 
**projected_spend_micros** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_pacing_month_response import LinkedInPacingMonthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInPacingMonthResponse from a JSON string
linked_in_pacing_month_response_instance = LinkedInPacingMonthResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInPacingMonthResponse.to_json())

# convert the object into a dict
linked_in_pacing_month_response_dict = linked_in_pacing_month_response_instance.to_dict()
# create an instance of LinkedInPacingMonthResponse from a dict
linked_in_pacing_month_response_from_dict = LinkedInPacingMonthResponse.from_dict(linked_in_pacing_month_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


