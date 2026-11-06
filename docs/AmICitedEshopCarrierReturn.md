# AmICitedEshopCarrierReturn

One carrier's return observations and associated cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier** | **str** |  | 
**shipments** | **int** |  | 
**returned_orders** | **int** |  | 
**credit_notes** | **int** |  | 
**refund_net_micros** | **int** |  | 
**fulfillment_cost_micros** | **int** |  | 
**return_rate** | **float** |  | 
**has_confidence** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_carrier_return import AmICitedEshopCarrierReturn

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCarrierReturn from a JSON string
am_i_cited_eshop_carrier_return_instance = AmICitedEshopCarrierReturn.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCarrierReturn.to_json())

# convert the object into a dict
am_i_cited_eshop_carrier_return_dict = am_i_cited_eshop_carrier_return_instance.to_dict()
# create an instance of AmICitedEshopCarrierReturn from a dict
am_i_cited_eshop_carrier_return_from_dict = AmICitedEshopCarrierReturn.from_dict(am_i_cited_eshop_carrier_return_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


