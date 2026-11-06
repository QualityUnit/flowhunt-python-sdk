# AmICitedStrikingDistancePageResponse

One page and the striking-distance queries it owns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**position** | **float** |  | 
**query_count** | **int** |  | 
**modelled_clicks** | **float** |  | 
**opportunity_clicks** | **float** |  | 
**authority_score** | **int** |  | [optional] 
**feasibility** | **float** |  | [optional] 
**adjusted_opportunity_clicks** | **float** |  | 
**previous_clicks** | **int** |  | [optional] 
**clicks_change** | **float** |  | [optional] 
**suggested_action** | [**StrikingDistanceAction**](StrikingDistanceAction.md) |  | 
**effort** | [**StrikingDistanceEffort**](StrikingDistanceEffort.md) |  | 
**priority_score** | **float** |  | 
**revenue_per_visit** | [**List[AmICitedStrikingDistanceMoneyResponse]**](AmICitedStrikingDistanceMoneyResponse.md) |  | [optional] 
**opportunity_value** | [**List[AmICitedStrikingDistanceMoneyResponse]**](AmICitedStrikingDistanceMoneyResponse.md) |  | [optional] 
**value_source** | [**StrikingDistanceValueSource**](StrikingDistanceValueSource.md) |  | [optional] 
**value_covered_share** | **float** |  | [optional] 
**queries** | [**List[AmICitedStrikingDistanceQueryResponse]**](AmICitedStrikingDistanceQueryResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_striking_distance_page_response import AmICitedStrikingDistancePageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedStrikingDistancePageResponse from a JSON string
am_i_cited_striking_distance_page_response_instance = AmICitedStrikingDistancePageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedStrikingDistancePageResponse.to_json())

# convert the object into a dict
am_i_cited_striking_distance_page_response_dict = am_i_cited_striking_distance_page_response_instance.to_dict()
# create an instance of AmICitedStrikingDistancePageResponse from a dict
am_i_cited_striking_distance_page_response_from_dict = AmICitedStrikingDistancePageResponse.from_dict(am_i_cited_striking_distance_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


