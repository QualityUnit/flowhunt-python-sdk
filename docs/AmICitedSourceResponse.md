# AmICitedSourceResponse

Response payload representing a single AmICited cited source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**prompt_id** | **str** |  | 
**provider** | **str** |  | 
**url** | **str** |  | 
**domain_name** | **str** |  | 
**title** | **str** |  | [optional] 
**snippet** | **str** |  | [optional] 
**position** | **int** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_response import AmICitedSourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceResponse from a JSON string
am_i_cited_source_response_instance = AmICitedSourceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceResponse.to_json())

# convert the object into a dict
am_i_cited_source_response_dict = am_i_cited_source_response_instance.to_dict()
# create an instance of AmICitedSourceResponse from a dict
am_i_cited_source_response_from_dict = AmICitedSourceResponse.from_dict(am_i_cited_source_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


