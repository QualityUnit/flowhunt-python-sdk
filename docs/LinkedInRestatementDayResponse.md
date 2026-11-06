# LinkedInRestatementDayResponse

Carry import growth for one LinkedIn report date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**first_import_at** | **datetime** |  | 
**latest_import_at** | **datetime** |  | 
**imports** | **int** |  | 
**first_conversions** | **float** |  | 
**latest_conversions** | **float** |  | 
**at_7d_conversions** | **float** |  | 
**at_30d_conversions** | **float** |  | 
**restated_conversions** | **float** |  | 
**restated_share** | **float** |  | 
**settled** | **bool** |  | 

## Example

```python
from flowhunt.models.linked_in_restatement_day_response import LinkedInRestatementDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInRestatementDayResponse from a JSON string
linked_in_restatement_day_response_instance = LinkedInRestatementDayResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInRestatementDayResponse.to_json())

# convert the object into a dict
linked_in_restatement_day_response_dict = linked_in_restatement_day_response_instance.to_dict()
# create an instance of LinkedInRestatementDayResponse from a dict
linked_in_restatement_day_response_from_dict = LinkedInRestatementDayResponse.from_dict(linked_in_restatement_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


