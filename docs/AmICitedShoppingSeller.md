# AmICitedShoppingSeller

A seller named on the product cards, or the shop's domain if unnamed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**seller** | **str** |  | 
**appearances** | **int** |  | 
**channels** | **Dict[str, int]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_shopping_seller import AmICitedShoppingSeller

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShoppingSeller from a JSON string
am_i_cited_shopping_seller_instance = AmICitedShoppingSeller.from_json(json)
# print the JSON string representation of the object
print(AmICitedShoppingSeller.to_json())

# convert the object into a dict
am_i_cited_shopping_seller_dict = am_i_cited_shopping_seller_instance.to_dict()
# create an instance of AmICitedShoppingSeller from a dict
am_i_cited_shopping_seller_from_dict = AmICitedShoppingSeller.from_dict(am_i_cited_shopping_seller_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


