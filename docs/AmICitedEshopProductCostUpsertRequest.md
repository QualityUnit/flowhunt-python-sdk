# AmICitedEshopProductCostUpsertRequest

One product's purchase cost over one period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**effective_from** | **date** |  | 
**effective_to** | **date** |  | [optional] 
**unit_cost_micros** | **int** |  | 
**cost_source** | [**CostSource**](CostSource.md) | How the operator supplied this figure. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_cost_upsert_request import AmICitedEshopProductCostUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductCostUpsertRequest from a JSON string
am_i_cited_eshop_product_cost_upsert_request_instance = AmICitedEshopProductCostUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductCostUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_product_cost_upsert_request_dict = am_i_cited_eshop_product_cost_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopProductCostUpsertRequest from a dict
am_i_cited_eshop_product_cost_upsert_request_from_dict = AmICitedEshopProductCostUpsertRequest.from_dict(am_i_cited_eshop_product_cost_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


