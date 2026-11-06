# ProductFruitsKBLanguagesResponse

The distinct language codes present in the workspace's knowledge base.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**languages** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.product_fruits_kb_languages_response import ProductFruitsKBLanguagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProductFruitsKBLanguagesResponse from a JSON string
product_fruits_kb_languages_response_instance = ProductFruitsKBLanguagesResponse.from_json(json)
# print the JSON string representation of the object
print(ProductFruitsKBLanguagesResponse.to_json())

# convert the object into a dict
product_fruits_kb_languages_response_dict = product_fruits_kb_languages_response_instance.to_dict()
# create an instance of ProductFruitsKBLanguagesResponse from a dict
product_fruits_kb_languages_response_from_dict = ProductFruitsKBLanguagesResponse.from_dict(product_fruits_kb_languages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


