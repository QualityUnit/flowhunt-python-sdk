# LlmsTxtActivitySchema

One tool call the generator's agent made: a kind, and a URL for a fetch.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**target** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.llms_txt_activity_schema import LlmsTxtActivitySchema

# TODO update the JSON string below
json = "{}"
# create an instance of LlmsTxtActivitySchema from a JSON string
llms_txt_activity_schema_instance = LlmsTxtActivitySchema.from_json(json)
# print the JSON string representation of the object
print(LlmsTxtActivitySchema.to_json())

# convert the object into a dict
llms_txt_activity_schema_dict = llms_txt_activity_schema_instance.to_dict()
# create an instance of LlmsTxtActivitySchema from a dict
llms_txt_activity_schema_from_dict = LlmsTxtActivitySchema.from_dict(llms_txt_activity_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


