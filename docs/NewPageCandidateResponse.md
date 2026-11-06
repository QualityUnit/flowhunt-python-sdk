# NewPageCandidateResponse

A coherent group of uncovered sub-questions with no page near any of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**size** | **int** |  | 
**query_ids** | **List[str]** |  | 
**queries** | **List[str]** |  | 

## Example

```python
from flowhunt.models.new_page_candidate_response import NewPageCandidateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NewPageCandidateResponse from a JSON string
new_page_candidate_response_instance = NewPageCandidateResponse.from_json(json)
# print the JSON string representation of the object
print(NewPageCandidateResponse.to_json())

# convert the object into a dict
new_page_candidate_response_dict = new_page_candidate_response_instance.to_dict()
# create an instance of NewPageCandidateResponse from a dict
new_page_candidate_response_from_dict = NewPageCandidateResponse.from_dict(new_page_candidate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


