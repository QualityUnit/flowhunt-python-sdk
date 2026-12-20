# BacklinkStatisticsSegmentSchema

One row of a breakdown of the links added in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**label** | **str** |  | [optional] 
**added** | **int** |  | 
**active** | **int** |  | 
**average_domain_rank** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.backlink_statistics_segment_schema import BacklinkStatisticsSegmentSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkStatisticsSegmentSchema from a JSON string
backlink_statistics_segment_schema_instance = BacklinkStatisticsSegmentSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkStatisticsSegmentSchema.to_json())

# convert the object into a dict
backlink_statistics_segment_schema_dict = backlink_statistics_segment_schema_instance.to_dict()
# create an instance of BacklinkStatisticsSegmentSchema from a dict
backlink_statistics_segment_schema_from_dict = BacklinkStatisticsSegmentSchema.from_dict(backlink_statistics_segment_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


