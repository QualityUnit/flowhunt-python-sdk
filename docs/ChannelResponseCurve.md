# ChannelResponseCurve

Fitted response-grid summaries for one channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**points** | [**List[ResponseCurvePoint]**](ResponseCurvePoint.md) |  | 

## Example

```python
from flowhunt.models.channel_response_curve import ChannelResponseCurve

# TODO update the JSON string below
json = "{}"
# create an instance of ChannelResponseCurve from a JSON string
channel_response_curve_instance = ChannelResponseCurve.from_json(json)
# print the JSON string representation of the object
print(ChannelResponseCurve.to_json())

# convert the object into a dict
channel_response_curve_dict = channel_response_curve_instance.to_dict()
# create an instance of ChannelResponseCurve from a dict
channel_response_curve_from_dict = ChannelResponseCurve.from_dict(channel_response_curve_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


