# AmICitedTrafficChannelRow

One GA4 channel and the sessions it brought.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**visits** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_traffic_channel_row import AmICitedTrafficChannelRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTrafficChannelRow from a JSON string
am_i_cited_traffic_channel_row_instance = AmICitedTrafficChannelRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedTrafficChannelRow.to_json())

# convert the object into a dict
am_i_cited_traffic_channel_row_dict = am_i_cited_traffic_channel_row_instance.to_dict()
# create an instance of AmICitedTrafficChannelRow from a dict
am_i_cited_traffic_channel_row_from_dict = AmICitedTrafficChannelRow.from_dict(am_i_cited_traffic_channel_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


