# BacklinkStatisticsDaySchema

One day of added links and status-change events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**added** | **int** |  | 
**added_by** | **Dict[str, int]** |  | [optional] 
**gained** | **int** |  | 
**restored** | **int** |  | 
**lost** | **int** |  | 
**unreachable** | **int** |  | 
**domain_rank_sum** | **float** |  | 
**domain_ranked** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_statistics_day_schema import BacklinkStatisticsDaySchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkStatisticsDaySchema from a JSON string
backlink_statistics_day_schema_instance = BacklinkStatisticsDaySchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkStatisticsDaySchema.to_json())

# convert the object into a dict
backlink_statistics_day_schema_dict = backlink_statistics_day_schema_instance.to_dict()
# create an instance of BacklinkStatisticsDaySchema from a dict
backlink_statistics_day_schema_from_dict = BacklinkStatisticsDaySchema.from_dict(backlink_statistics_day_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


