# AmICitedEshopBuyerUnitEconomics

Value, cost, and contribution per order for one buyer type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyer_type** | [**BuyerType**](BuyerType.md) |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**cost_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**aov_micros** | **float** |  | 
**contribution_per_order_micros** | **float** |  | 
**cost_per_order_micros** | **float** |  | 
**has_confidence** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_buyer_unit_economics import AmICitedEshopBuyerUnitEconomics

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopBuyerUnitEconomics from a JSON string
am_i_cited_eshop_buyer_unit_economics_instance = AmICitedEshopBuyerUnitEconomics.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopBuyerUnitEconomics.to_json())

# convert the object into a dict
am_i_cited_eshop_buyer_unit_economics_dict = am_i_cited_eshop_buyer_unit_economics_instance.to_dict()
# create an instance of AmICitedEshopBuyerUnitEconomics from a dict
am_i_cited_eshop_buyer_unit_economics_from_dict = AmICitedEshopBuyerUnitEconomics.from_dict(am_i_cited_eshop_buyer_unit_economics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


