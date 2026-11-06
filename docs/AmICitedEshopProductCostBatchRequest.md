# AmICitedEshopProductCostBatchRequest

What several products cost from today onward.  Bounded because it is applied one product at a time against the same period rules as a single edit; a table's worth of products is hundreds, not hundreds of thousands, and the CSV import exists for the latter.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**costs** | [**List[AmICitedEshopProductCostSetRequest]**](AmICitedEshopProductCostSetRequest.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_cost_batch_request import AmICitedEshopProductCostBatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductCostBatchRequest from a JSON string
am_i_cited_eshop_product_cost_batch_request_instance = AmICitedEshopProductCostBatchRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductCostBatchRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_product_cost_batch_request_dict = am_i_cited_eshop_product_cost_batch_request_instance.to_dict()
# create an instance of AmICitedEshopProductCostBatchRequest from a dict
am_i_cited_eshop_product_cost_batch_request_from_dict = AmICitedEshopProductCostBatchRequest.from_dict(am_i_cited_eshop_product_cost_batch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


