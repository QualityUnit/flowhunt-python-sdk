# AmICitedEshopProductCostSetRequest

What one product costs from today onward.  No dates: this is the products table's one-field edit, and the date is always today. A period the operator dates themselves goes through the upsert request above, which carries both ends.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**unit_cost_micros** | **int** | Integer micros, so a cent survives the round trip | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_cost_set_request import AmICitedEshopProductCostSetRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductCostSetRequest from a JSON string
am_i_cited_eshop_product_cost_set_request_instance = AmICitedEshopProductCostSetRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductCostSetRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_product_cost_set_request_dict = am_i_cited_eshop_product_cost_set_request_instance.to_dict()
# create an instance of AmICitedEshopProductCostSetRequest from a dict
am_i_cited_eshop_product_cost_set_request_from_dict = AmICitedEshopProductCostSetRequest.from_dict(am_i_cited_eshop_product_cost_set_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


