# AmICitedStrikingDistanceQueryResponse

One striking-distance query on the page that owns it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **str** |  | 
**keyword_raw** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**position** | **float** |  | 
**modelled_clicks** | **float** |  | 
**opportunity_clicks** | **float** |  | 
**opportunity_value** | [**List[AmICitedStrikingDistanceMoneyResponse]**](AmICitedStrikingDistanceMoneyResponse.md) |  | [optional] 
**value_source** | [**StrikingDistanceValueSource**](StrikingDistanceValueSource.md) |  | [optional] 
**engines** | [**List[AmICitedStrikingDistanceEngineResponse]**](AmICitedStrikingDistanceEngineResponse.md) |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_striking_distance_query_response import AmICitedStrikingDistanceQueryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedStrikingDistanceQueryResponse from a JSON string
am_i_cited_striking_distance_query_response_instance = AmICitedStrikingDistanceQueryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedStrikingDistanceQueryResponse.to_json())

# convert the object into a dict
am_i_cited_striking_distance_query_response_dict = am_i_cited_striking_distance_query_response_instance.to_dict()
# create an instance of AmICitedStrikingDistanceQueryResponse from a dict
am_i_cited_striking_distance_query_response_from_dict = AmICitedStrikingDistanceQueryResponse.from_dict(am_i_cited_striking_distance_query_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


