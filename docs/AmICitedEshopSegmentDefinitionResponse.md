# AmICitedEshopSegmentDefinitionResponse

One saved rule set, as the builder screen reads it back.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**definition_id** | **str** |  | 
**name** | **str** |  | 
**rule** | **Dict[str, object]** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_definition_response import AmICitedEshopSegmentDefinitionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentDefinitionResponse from a JSON string
am_i_cited_eshop_segment_definition_response_instance = AmICitedEshopSegmentDefinitionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentDefinitionResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_definition_response_dict = am_i_cited_eshop_segment_definition_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentDefinitionResponse from a dict
am_i_cited_eshop_segment_definition_response_from_dict = AmICitedEshopSegmentDefinitionResponse.from_dict(am_i_cited_eshop_segment_definition_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


