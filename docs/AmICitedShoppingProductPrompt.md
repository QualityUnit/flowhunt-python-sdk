# AmICitedShoppingProductPrompt

A tracked prompt whose answers showed the product.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**prompt** | **str** |  | 
**appearances** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_shopping_product_prompt import AmICitedShoppingProductPrompt

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShoppingProductPrompt from a JSON string
am_i_cited_shopping_product_prompt_instance = AmICitedShoppingProductPrompt.from_json(json)
# print the JSON string representation of the object
print(AmICitedShoppingProductPrompt.to_json())

# convert the object into a dict
am_i_cited_shopping_product_prompt_dict = am_i_cited_shopping_product_prompt_instance.to_dict()
# create an instance of AmICitedShoppingProductPrompt from a dict
am_i_cited_shopping_product_prompt_from_dict = AmICitedShoppingProductPrompt.from_dict(am_i_cited_shopping_product_prompt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


