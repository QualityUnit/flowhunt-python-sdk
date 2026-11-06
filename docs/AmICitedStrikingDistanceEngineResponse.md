# AmICitedStrikingDistanceEngineResponse

One search engine's position on one query.  The report's most actionable column: a query at 8 on Google and 2 on Bing is a Google-specific problem, which an aggregate across engines would hide.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**position** | **float** |  | [optional] 
**impressions** | **int** |  | 
**clicks** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_striking_distance_engine_response import AmICitedStrikingDistanceEngineResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedStrikingDistanceEngineResponse from a JSON string
am_i_cited_striking_distance_engine_response_instance = AmICitedStrikingDistanceEngineResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedStrikingDistanceEngineResponse.to_json())

# convert the object into a dict
am_i_cited_striking_distance_engine_response_dict = am_i_cited_striking_distance_engine_response_instance.to_dict()
# create an instance of AmICitedStrikingDistanceEngineResponse from a dict
am_i_cited_striking_distance_engine_response_from_dict = AmICitedStrikingDistanceEngineResponse.from_dict(am_i_cited_striking_distance_engine_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


