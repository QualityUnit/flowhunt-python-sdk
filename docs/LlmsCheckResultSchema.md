# LlmsCheckResultSchema

A single validation outcome for a report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**severity** | **str** |  | 
**passed** | **bool** |  | 
**message** | **str** |  | 

## Example

```python
from flowhunt.models.llms_check_result_schema import LlmsCheckResultSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LlmsCheckResultSchema from a JSON string
llms_check_result_schema_instance = LlmsCheckResultSchema.from_json(json)
# print the JSON string representation of the object
print(LlmsCheckResultSchema.to_json())

# convert the object into a dict
llms_check_result_schema_dict = llms_check_result_schema_instance.to_dict()
# create an instance of LlmsCheckResultSchema from a dict
llms_check_result_schema_from_dict = LlmsCheckResultSchema.from_dict(llms_check_result_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


