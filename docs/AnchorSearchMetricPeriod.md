# AnchorSearchMetricPeriod

Search-observation window and optional source dimensions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **date** |  | 
**until** | **date** |  | 
**platform** | **str** |  | [optional] [default to 'gsc']
**aggregation** | **str** |  | [optional] [default to 'query_page_observations']
**countries** | **List[str]** |  | [optional] 
**devices** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_metric_period import AnchorSearchMetricPeriod

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchMetricPeriod from a JSON string
anchor_search_metric_period_instance = AnchorSearchMetricPeriod.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchMetricPeriod.to_json())

# convert the object into a dict
anchor_search_metric_period_dict = anchor_search_metric_period_instance.to_dict()
# create an instance of AnchorSearchMetricPeriod from a dict
anchor_search_metric_period_from_dict = AnchorSearchMetricPeriod.from_dict(anchor_search_metric_period_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


