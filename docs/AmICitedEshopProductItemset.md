# AmICitedEshopProductItemset

One combination of products, and how the baskets treated it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_keys** | **List[str]** |  | 
**baskets** | **int** |  | 
**support** | **float** |  | 
**lift** | **float** | How much more often the combination happens than independence predicts. 1 is chance, above 1 attraction, below 1 avoidance. Null only when one of its products sold in no basket, which leaves nothing to predict from. | 
**confidence_forward** | **float** | P(second | first). Absent for a triple, which has three antecedents to choose from and no canonical direction. | 
**confidence_reverse** | **float** | P(first | second). | 
**value_uplift_micros** | **int** | Mean order value of the baskets holding this set less the mean of those that do not. Null when either side has no baskets to average, which is not an uplift of zero. | 
**contribution_micros** | **int** | Contribution of the baskets holding the set. Null when any of them has a line whose cost was assumed rather than measured -- a partial contribution is an unknown one, not a smaller one. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_itemset import AmICitedEshopProductItemset

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductItemset from a JSON string
am_i_cited_eshop_product_itemset_instance = AmICitedEshopProductItemset.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductItemset.to_json())

# convert the object into a dict
am_i_cited_eshop_product_itemset_dict = am_i_cited_eshop_product_itemset_instance.to_dict()
# create an instance of AmICitedEshopProductItemset from a dict
am_i_cited_eshop_product_itemset_from_dict = AmICitedEshopProductItemset.from_dict(am_i_cited_eshop_product_itemset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


