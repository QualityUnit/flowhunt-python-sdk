# AmICitedEshopSegmentDefinitionUpsertRequest

One saved rule set, and the name it appears under on the segments page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**definition_id** | **str** | Omit to create; supply to edit an existing definition | [optional] 
**name** | **str** |  | 
**rule** | [**AmICitedEshopSegmentGroupRequest**](AmICitedEshopSegmentGroupRequest.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_definition_upsert_request import AmICitedEshopSegmentDefinitionUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentDefinitionUpsertRequest from a JSON string
am_i_cited_eshop_segment_definition_upsert_request_instance = AmICitedEshopSegmentDefinitionUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentDefinitionUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_definition_upsert_request_dict = am_i_cited_eshop_segment_definition_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopSegmentDefinitionUpsertRequest from a dict
am_i_cited_eshop_segment_definition_upsert_request_from_dict = AmICitedEshopSegmentDefinitionUpsertRequest.from_dict(am_i_cited_eshop_segment_definition_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


