# BacklinkStatisticsResponse

How many backlinks were added, by whom, and how links changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**previous_start_date** | **date** |  | 
**previous_end_date** | **date** |  | 
**days** | [**List[BacklinkStatisticsDaySchema]**](BacklinkStatisticsDaySchema.md) |  | 
**current** | [**BacklinkStatisticsTotalsSchema**](BacklinkStatisticsTotalsSchema.md) |  | 
**previous** | [**BacklinkStatisticsTotalsSchema**](BacklinkStatisticsTotalsSchema.md) |  | 
**people** | [**List[BacklinkStatisticsSegmentSchema]**](BacklinkStatisticsSegmentSchema.md) |  | 
**source_domains** | [**List[BacklinkStatisticsSegmentSchema]**](BacklinkStatisticsSegmentSchema.md) |  | 
**destinations** | [**List[BacklinkStatisticsSegmentSchema]**](BacklinkStatisticsSegmentSchema.md) |  | 
**link_types** | [**List[BacklinkStatisticsSegmentSchema]**](BacklinkStatisticsSegmentSchema.md) |  | 
**statuses** | [**List[BacklinkStatisticsSegmentSchema]**](BacklinkStatisticsSegmentSchema.md) |  | 
**domain_rank_bands** | [**List[BacklinkStatisticsSegmentSchema]**](BacklinkStatisticsSegmentSchema.md) |  | 

## Example

```python
from flowhunt.models.backlink_statistics_response import BacklinkStatisticsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkStatisticsResponse from a JSON string
backlink_statistics_response_instance = BacklinkStatisticsResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkStatisticsResponse.to_json())

# convert the object into a dict
backlink_statistics_response_dict = backlink_statistics_response_instance.to_dict()
# create an instance of BacklinkStatisticsResponse from a dict
backlink_statistics_response_from_dict = BacklinkStatisticsResponse.from_dict(backlink_statistics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


