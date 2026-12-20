# BrokenPageSchema

A page of the domain that other sites link to and that errors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**status_code** | **int** |  | [optional] 
**referring_domains** | **int** |  | 
**backlinks** | **int** |  | 
**location** | **str** |  | [optional] 
**suggested_redirect** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.broken_page_schema import BrokenPageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BrokenPageSchema from a JSON string
broken_page_schema_instance = BrokenPageSchema.from_json(json)
# print the JSON string representation of the object
print(BrokenPageSchema.to_json())

# convert the object into a dict
broken_page_schema_dict = broken_page_schema_instance.to_dict()
# create an instance of BrokenPageSchema from a dict
broken_page_schema_from_dict = BrokenPageSchema.from_dict(broken_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


