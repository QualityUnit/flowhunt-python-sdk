# AuthorityFlowResponse

Authority flow, or why it cannot be drawn yet.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**fetched_at** | **str** |  | [optional] 
**audit_scan_date** | **date** |  | [optional] 
**rows** | [**List[AuthorityFlowRowSchema]**](AuthorityFlowRowSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.authority_flow_response import AuthorityFlowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorityFlowResponse from a JSON string
authority_flow_response_instance = AuthorityFlowResponse.from_json(json)
# print the JSON string representation of the object
print(AuthorityFlowResponse.to_json())

# convert the object into a dict
authority_flow_response_dict = authority_flow_response_instance.to_dict()
# create an instance of AuthorityFlowResponse from a dict
authority_flow_response_from_dict = AuthorityFlowResponse.from_dict(authority_flow_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


