# ChannelMetric

Posterior contribution and unit-correct economics for one channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**source** | [**MmmChannelSource**](MmmChannelSource.md) |  | [optional] 
**activity_unit** | **str** |  | [optional] [default to 'impressions']
**controllable** | **bool** |  | [optional] [default to True]
**spend_micros** | **int** |  | [optional] 
**incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | 
**roi** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] 
**cost_per_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] 
**contribution_profit_micros** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] 
**cost_coverage_ratio** | **float** |  | 

## Example

```python
from flowhunt.models.channel_metric import ChannelMetric

# TODO update the JSON string below
json = "{}"
# create an instance of ChannelMetric from a JSON string
channel_metric_instance = ChannelMetric.from_json(json)
# print the JSON string representation of the object
print(ChannelMetric.to_json())

# convert the object into a dict
channel_metric_dict = channel_metric_instance.to_dict()
# create an instance of ChannelMetric from a dict
channel_metric_from_dict = ChannelMetric.from_dict(channel_metric_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


