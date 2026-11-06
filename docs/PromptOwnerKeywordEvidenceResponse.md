# PromptOwnerKeywordEvidenceResponse

Selected-window organic evidence connecting a keyword to a page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**platform** | **str** |  | [optional] 
**match_type** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.prompt_owner_keyword_evidence_response import PromptOwnerKeywordEvidenceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptOwnerKeywordEvidenceResponse from a JSON string
prompt_owner_keyword_evidence_response_instance = PromptOwnerKeywordEvidenceResponse.from_json(json)
# print the JSON string representation of the object
print(PromptOwnerKeywordEvidenceResponse.to_json())

# convert the object into a dict
prompt_owner_keyword_evidence_response_dict = prompt_owner_keyword_evidence_response_instance.to_dict()
# create an instance of PromptOwnerKeywordEvidenceResponse from a dict
prompt_owner_keyword_evidence_response_from_dict = PromptOwnerKeywordEvidenceResponse.from_dict(prompt_owner_keyword_evidence_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


