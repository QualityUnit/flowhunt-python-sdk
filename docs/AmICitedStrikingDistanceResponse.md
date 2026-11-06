# AmICitedStrikingDistanceResponse

One page of striking-distance pages, ordered by priority by default.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedStrikingDistanceDateRangeResponse**](AmICitedStrikingDistanceDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedStrikingDistanceDateRangeResponse**](AmICitedStrikingDistanceDateRangeResponse.md) |  | [optional] 
**grain** | **str** |  | 
**platforms** | **List[str]** |  | [optional] 
**band** | [**AmICitedStrikingDistanceBandResponse**](AmICitedStrikingDistanceBandResponse.md) |  | 
**upside** | [**AmICitedStrikingDistanceUpsideResponse**](AmICitedStrikingDistanceUpsideResponse.md) |  | 
**items** | [**List[AmICitedStrikingDistancePageResponse]**](AmICitedStrikingDistancePageResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_striking_distance_response import AmICitedStrikingDistanceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedStrikingDistanceResponse from a JSON string
am_i_cited_striking_distance_response_instance = AmICitedStrikingDistanceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedStrikingDistanceResponse.to_json())

# convert the object into a dict
am_i_cited_striking_distance_response_dict = am_i_cited_striking_distance_response_instance.to_dict()
# create an instance of AmICitedStrikingDistanceResponse from a dict
am_i_cited_striking_distance_response_from_dict = AmICitedStrikingDistanceResponse.from_dict(am_i_cited_striking_distance_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


