# AmICitedEshopProductBuyerLifetime

What this product's buyers are worth, and how long they stay.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyers** | **int** | Buyers the segment mart knows. A customer imported since its last whole-table refresh has orders but no standing yet, so this can sit below the repeat block&#39;s count. | 
**ltv_micros** | **float** |  | 
**contribution_micros** | **float** |  | 
**lifespan_days** | **float** |  | 
**orders** | **float** |  | 
**churned** | **int** |  | 
**churn_rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_buyer_lifetime import AmICitedEshopProductBuyerLifetime

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductBuyerLifetime from a JSON string
am_i_cited_eshop_product_buyer_lifetime_instance = AmICitedEshopProductBuyerLifetime.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductBuyerLifetime.to_json())

# convert the object into a dict
am_i_cited_eshop_product_buyer_lifetime_dict = am_i_cited_eshop_product_buyer_lifetime_instance.to_dict()
# create an instance of AmICitedEshopProductBuyerLifetime from a dict
am_i_cited_eshop_product_buyer_lifetime_from_dict = AmICitedEshopProductBuyerLifetime.from_dict(am_i_cited_eshop_product_buyer_lifetime_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


