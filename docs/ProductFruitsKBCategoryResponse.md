# ProductFruitsKBCategoryResponse

One knowledge base category, flattened to a single display language.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**correlation_id** | **str** |  | [optional] 
**name** | **str** |  | 
**description** | **str** |  | 
**parent_category_id** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.product_fruits_kb_category_response import ProductFruitsKBCategoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProductFruitsKBCategoryResponse from a JSON string
product_fruits_kb_category_response_instance = ProductFruitsKBCategoryResponse.from_json(json)
# print the JSON string representation of the object
print(ProductFruitsKBCategoryResponse.to_json())

# convert the object into a dict
product_fruits_kb_category_response_dict = product_fruits_kb_category_response_instance.to_dict()
# create an instance of ProductFruitsKBCategoryResponse from a dict
product_fruits_kb_category_response_from_dict = ProductFruitsKBCategoryResponse.from_dict(product_fruits_kb_category_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


