# AmICitedEshopCacRoasResponse

Measured performance with explicit attribution and platform scope.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_days** | [**List[AmICitedCacRoasRow]**](AmICitedCacRoasRow.md) |  | 
**channel_rollups** | [**List[AmICitedCacRoasChannelRollup]**](AmICitedCacRoasChannelRollup.md) |  | 
**model** | **str** |  | 
**lookback_days** | **int** |  | 
**platforms_included** | **List[str]** |  | 
**reporting_currency** | **str** |  | 
**diagnostics** | **Dict[str, int]** |  | 
**revenue_basis** | **str** |  | 
**available_bases** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cac_roas_response import AmICitedEshopCacRoasResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCacRoasResponse from a JSON string
am_i_cited_eshop_cac_roas_response_instance = AmICitedEshopCacRoasResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCacRoasResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_cac_roas_response_dict = am_i_cited_eshop_cac_roas_response_instance.to_dict()
# create an instance of AmICitedEshopCacRoasResponse from a dict
am_i_cited_eshop_cac_roas_response_from_dict = AmICitedEshopCacRoasResponse.from_dict(am_i_cited_eshop_cac_roas_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


