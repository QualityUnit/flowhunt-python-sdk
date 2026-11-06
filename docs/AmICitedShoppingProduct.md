# AmICitedShoppingProduct

One of the most shown products, described by its newest card.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**seller** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**price** | **float** |  | [optional] 
**currency** | **str** |  | [optional] 
**rating_value** | **float** |  | [optional] 
**rating_votes** | **int** |  | [optional] 
**appearances** | **int** |  | 
**avg_position** | **float** |  | [optional] 
**channels** | **Dict[str, int]** |  | 
**prompts** | [**List[AmICitedShoppingProductPrompt]**](AmICitedShoppingProductPrompt.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.am_i_cited_shopping_product import AmICitedShoppingProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShoppingProduct from a JSON string
am_i_cited_shopping_product_instance = AmICitedShoppingProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedShoppingProduct.to_json())

# convert the object into a dict
am_i_cited_shopping_product_dict = am_i_cited_shopping_product_instance.to_dict()
# create an instance of AmICitedShoppingProduct from a dict
am_i_cited_shopping_product_from_dict = AmICitedShoppingProduct.from_dict(am_i_cited_shopping_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


