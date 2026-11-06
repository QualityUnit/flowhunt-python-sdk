# AmICitedEshopSegmentDefinitionListResponse

Every definition a domain has saved, and what a new one may say.  The vocabulary rides along with the list rather than sitting on an endpoint of its own, because the builder screen needs both to render at all and a second round trip to draw a dropdown is a second way for the two to disagree about which fields exist.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**definitions** | [**List[AmICitedEshopSegmentDefinitionResponse]**](AmICitedEshopSegmentDefinitionResponse.md) |  | 
**available_fields** | **List[str]** | Every customer field a condition may name, derived from the segment mart&#39;s own columns rather than listed by hand. | 
**available_operators** | **List[str]** |  | 
**max_depth** | **int** |  | [optional] [default to 3]
**max_predicates** | **int** |  | [optional] [default to 50]

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_definition_list_response import AmICitedEshopSegmentDefinitionListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentDefinitionListResponse from a JSON string
am_i_cited_eshop_segment_definition_list_response_instance = AmICitedEshopSegmentDefinitionListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentDefinitionListResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_definition_list_response_dict = am_i_cited_eshop_segment_definition_list_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentDefinitionListResponse from a dict
am_i_cited_eshop_segment_definition_list_response_from_dict = AmICitedEshopSegmentDefinitionListResponse.from_dict(am_i_cited_eshop_segment_definition_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


