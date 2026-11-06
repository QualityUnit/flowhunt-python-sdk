# AmICitedEshopPriceElasticity

A log-log slope, and everything needed to distrust it properly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slope** | **float** |  | 
**r_squared** | **float** |  | 
**observations** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_price_elasticity import AmICitedEshopPriceElasticity

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPriceElasticity from a JSON string
am_i_cited_eshop_price_elasticity_instance = AmICitedEshopPriceElasticity.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPriceElasticity.to_json())

# convert the object into a dict
am_i_cited_eshop_price_elasticity_dict = am_i_cited_eshop_price_elasticity_instance.to_dict()
# create an instance of AmICitedEshopPriceElasticity from a dict
am_i_cited_eshop_price_elasticity_from_dict = AmICitedEshopPriceElasticity.from_dict(am_i_cited_eshop_price_elasticity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


