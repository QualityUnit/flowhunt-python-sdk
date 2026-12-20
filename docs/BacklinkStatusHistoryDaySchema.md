# BacklinkStatusHistoryDaySchema

How many backlinks stood in each status on one day, and what changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**pending** | **int** |  | 
**active** | **int** |  | 
**lost** | **int** |  | 
**not_found** | **int** |  | 
**unreachable** | **int** |  | 
**gained** | **int** |  | 
**restored** | **int** |  | 
**lost_events** | **int** |  | 
**unreachable_events** | **int** |  | 
**average_active_domain_rank** | **float** |  | [optional] 
**active_domain_ranked** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_status_history_day_schema import BacklinkStatusHistoryDaySchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkStatusHistoryDaySchema from a JSON string
backlink_status_history_day_schema_instance = BacklinkStatusHistoryDaySchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkStatusHistoryDaySchema.to_json())

# convert the object into a dict
backlink_status_history_day_schema_dict = backlink_status_history_day_schema_instance.to_dict()
# create an instance of BacklinkStatusHistoryDaySchema from a dict
backlink_status_history_day_schema_from_dict = BacklinkStatusHistoryDaySchema.from_dict(backlink_status_history_day_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


