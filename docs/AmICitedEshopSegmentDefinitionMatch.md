# AmICitedEshopSegmentDefinitionMatch

One customer a definition's predicate matches.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **str** |  | 
**orders** | **int** |  | 
**monetary_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**first_order_date** | **date** |  | 
**last_order_date** | **date** |  | 
**recency_days** | **int** |  | 
**average_gap_days** | **float** | This customer&#39;s median days between orders over the last five years, orders on one day counting as one visit. Null without a repeat visit, where the gap is unknown rather than zero. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_definition_match import AmICitedEshopSegmentDefinitionMatch

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentDefinitionMatch from a JSON string
am_i_cited_eshop_segment_definition_match_instance = AmICitedEshopSegmentDefinitionMatch.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentDefinitionMatch.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_definition_match_dict = am_i_cited_eshop_segment_definition_match_instance.to_dict()
# create an instance of AmICitedEshopSegmentDefinitionMatch from a dict
am_i_cited_eshop_segment_definition_match_from_dict = AmICitedEshopSegmentDefinitionMatch.from_dict(am_i_cited_eshop_segment_definition_match_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


