# BacklinkOrganicTimeseriesResponse

Organic clicks and impressions to enabled backlink destinations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**List[BacklinkTrafficPointSchema]**](BacklinkTrafficPointSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_organic_timeseries_response import BacklinkOrganicTimeseriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkOrganicTimeseriesResponse from a JSON string
backlink_organic_timeseries_response_instance = BacklinkOrganicTimeseriesResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkOrganicTimeseriesResponse.to_json())

# convert the object into a dict
backlink_organic_timeseries_response_dict = backlink_organic_timeseries_response_instance.to_dict()
# create an instance of BacklinkOrganicTimeseriesResponse from a dict
backlink_organic_timeseries_response_from_dict = BacklinkOrganicTimeseriesResponse.from_dict(backlink_organic_timeseries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


