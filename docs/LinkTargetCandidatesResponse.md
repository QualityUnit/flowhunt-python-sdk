# LinkTargetCandidatesResponse

Proposed priority pages from recent organic, paid and analytics data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_organic_source** | **bool** | False when no organic search source is connected | 
**window_days** | **int** |  | 
**candidates** | [**List[LinkTargetCandidateSchema]**](LinkTargetCandidateSchema.md) |  | 

## Example

```python
from flowhunt.models.link_target_candidates_response import LinkTargetCandidatesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetCandidatesResponse from a JSON string
link_target_candidates_response_instance = LinkTargetCandidatesResponse.from_json(json)
# print the JSON string representation of the object
print(LinkTargetCandidatesResponse.to_json())

# convert the object into a dict
link_target_candidates_response_dict = link_target_candidates_response_instance.to_dict()
# create an instance of LinkTargetCandidatesResponse from a dict
link_target_candidates_response_from_dict = LinkTargetCandidatesResponse.from_dict(link_target_candidates_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


