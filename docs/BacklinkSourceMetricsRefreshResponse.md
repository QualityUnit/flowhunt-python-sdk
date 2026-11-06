# BacklinkSourceMetricsRefreshResponse

Accepted state for an asynchronous source-metrics refresh.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**SourceMetricsState**](SourceMetricsState.md) |  | 
**charged** | **bool** |  | 

## Example

```python
from flowhunt.models.backlink_source_metrics_refresh_response import BacklinkSourceMetricsRefreshResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkSourceMetricsRefreshResponse from a JSON string
backlink_source_metrics_refresh_response_instance = BacklinkSourceMetricsRefreshResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkSourceMetricsRefreshResponse.to_json())

# convert the object into a dict
backlink_source_metrics_refresh_response_dict = backlink_source_metrics_refresh_response_instance.to_dict()
# create an instance of BacklinkSourceMetricsRefreshResponse from a dict
backlink_source_metrics_refresh_response_from_dict = BacklinkSourceMetricsRefreshResponse.from_dict(backlink_source_metrics_refresh_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


