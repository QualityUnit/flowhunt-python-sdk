# BacklinkDayStatusSchema

One day of backlink state and transition counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**active** | **int** |  | 
**lost** | **int** |  | 
**unreachable** | **int** |  | 
**gained_events** | **int** |  | 
**lost_events** | **int** |  | 
**restored_events** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_day_status_schema import BacklinkDayStatusSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkDayStatusSchema from a JSON string
backlink_day_status_schema_instance = BacklinkDayStatusSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkDayStatusSchema.to_json())

# convert the object into a dict
backlink_day_status_schema_dict = backlink_day_status_schema_instance.to_dict()
# create an instance of BacklinkDayStatusSchema from a dict
backlink_day_status_schema_from_dict = BacklinkDayStatusSchema.from_dict(backlink_day_status_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


