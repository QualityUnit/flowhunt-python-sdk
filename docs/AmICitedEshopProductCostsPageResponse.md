# AmICitedEshopProductCostsPageResponse

One page of purchase costs, with the total so the UI can paginate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedEshopProductCostResponse]**](AmICitedEshopProductCostResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_costs_page_response import AmICitedEshopProductCostsPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductCostsPageResponse from a JSON string
am_i_cited_eshop_product_costs_page_response_instance = AmICitedEshopProductCostsPageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductCostsPageResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_costs_page_response_dict = am_i_cited_eshop_product_costs_page_response_instance.to_dict()
# create an instance of AmICitedEshopProductCostsPageResponse from a dict
am_i_cited_eshop_product_costs_page_response_from_dict = AmICitedEshopProductCostsPageResponse.from_dict(am_i_cited_eshop_product_costs_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


