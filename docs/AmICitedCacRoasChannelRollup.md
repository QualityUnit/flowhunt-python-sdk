# AmICitedCacRoasChannelRollup

One reconciled channel aggregate across the requested range.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**model** | **str** |  | 
**lookback_days** | **int** |  | 
**cost_micros** | **int** |  | 
**cost_currency** | **str** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**value_currency** | **str** |  | 
**cac_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**roas** | **float** |  | 
**unpriced_value_currencies** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.am_i_cited_cac_roas_channel_rollup import AmICitedCacRoasChannelRollup

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCacRoasChannelRollup from a JSON string
am_i_cited_cac_roas_channel_rollup_instance = AmICitedCacRoasChannelRollup.from_json(json)
# print the JSON string representation of the object
print(AmICitedCacRoasChannelRollup.to_json())

# convert the object into a dict
am_i_cited_cac_roas_channel_rollup_dict = am_i_cited_cac_roas_channel_rollup_instance.to_dict()
# create an instance of AmICitedCacRoasChannelRollup from a dict
am_i_cited_cac_roas_channel_rollup_from_dict = AmICitedCacRoasChannelRollup.from_dict(am_i_cited_cac_roas_channel_rollup_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


