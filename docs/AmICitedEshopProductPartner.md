# AmICitedEshopProductPartner

One product bought alongside this one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**baskets** | **int** | Orders holding both this product and the partner. | 
**attach_rate** | **float** | Share of *this* product&#39;s orders that also held the partner. The figure a merchandiser acts on: it says how often recommending the partner here would be recommending something the buyer was going to add anyway. | 
**reverse_attach_rate** | **float** | Share of the *partner&#39;s* orders that also held this product. The asymmetry between the two says which of the pair is the anchor: a high attach rate with a low reverse means this product pulls the partner along, and the reverse means it rides on the partner. | 
**lift** | **float** | How much more often the two are bought together than independence predicts. The same number the bundles report gives the same pairing. | 
**value_uplift_micros** | **int** | Mean order value of the baskets holding both, less the mean of those that do not. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_partner import AmICitedEshopProductPartner

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductPartner from a JSON string
am_i_cited_eshop_product_partner_instance = AmICitedEshopProductPartner.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductPartner.to_json())

# convert the object into a dict
am_i_cited_eshop_product_partner_dict = am_i_cited_eshop_product_partner_instance.to_dict()
# create an instance of AmICitedEshopProductPartner from a dict
am_i_cited_eshop_product_partner_from_dict = AmICitedEshopProductPartner.from_dict(am_i_cited_eshop_product_partner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


