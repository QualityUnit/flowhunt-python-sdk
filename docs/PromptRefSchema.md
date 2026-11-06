# PromptRefSchema

Identifying info for the analyzed prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**content** | **str** |  | 

## Example

```python
from flowhunt.models.prompt_ref_schema import PromptRefSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PromptRefSchema from a JSON string
prompt_ref_schema_instance = PromptRefSchema.from_json(json)
# print the JSON string representation of the object
print(PromptRefSchema.to_json())

# convert the object into a dict
prompt_ref_schema_dict = prompt_ref_schema_instance.to_dict()
# create an instance of PromptRefSchema from a dict
prompt_ref_schema_from_dict = PromptRefSchema.from_dict(prompt_ref_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


