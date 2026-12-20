# AuthorityFlowRowSchema

A page other sites link to and the priority pages it misses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**referring_domains** | **int** |  | 
**missing** | [**List[FlowTargetSchema]**](FlowTargetSchema.md) |  | 

## Example

```python
from flowhunt.models.authority_flow_row_schema import AuthorityFlowRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorityFlowRowSchema from a JSON string
authority_flow_row_schema_instance = AuthorityFlowRowSchema.from_json(json)
# print the JSON string representation of the object
print(AuthorityFlowRowSchema.to_json())

# convert the object into a dict
authority_flow_row_schema_dict = authority_flow_row_schema_instance.to_dict()
# create an instance of AuthorityFlowRowSchema from a dict
authority_flow_row_schema_from_dict = AuthorityFlowRowSchema.from_dict(authority_flow_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


