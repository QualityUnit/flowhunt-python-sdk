# AmICitedEshopReconciliationChannelResponse

Transaction-bearing purchase conversion traceability for one channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**matched_conversions** | **int** |  | 
**unmatched_conversions** | **int** |  | 
**total_conversions** | **int** |  | 
**match_rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_reconciliation_channel_response import AmICitedEshopReconciliationChannelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopReconciliationChannelResponse from a JSON string
am_i_cited_eshop_reconciliation_channel_response_instance = AmICitedEshopReconciliationChannelResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopReconciliationChannelResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_reconciliation_channel_response_dict = am_i_cited_eshop_reconciliation_channel_response_instance.to_dict()
# create an instance of AmICitedEshopReconciliationChannelResponse from a dict
am_i_cited_eshop_reconciliation_channel_response_from_dict = AmICitedEshopReconciliationChannelResponse.from_dict(am_i_cited_eshop_reconciliation_channel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


