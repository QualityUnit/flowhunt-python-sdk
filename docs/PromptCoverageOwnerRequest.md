# PromptCoverageOwnerRequest

Request body for pinning an owning page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **str** |  | 

## Example

```python
from flowhunt.models.prompt_coverage_owner_request import PromptCoverageOwnerRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PromptCoverageOwnerRequest from a JSON string
prompt_coverage_owner_request_instance = PromptCoverageOwnerRequest.from_json(json)
# print the JSON string representation of the object
print(PromptCoverageOwnerRequest.to_json())

# convert the object into a dict
prompt_coverage_owner_request_dict = prompt_coverage_owner_request_instance.to_dict()
# create an instance of PromptCoverageOwnerRequest from a dict
prompt_coverage_owner_request_from_dict = PromptCoverageOwnerRequest.from_dict(prompt_coverage_owner_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


