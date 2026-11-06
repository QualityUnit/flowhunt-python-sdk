# AmICitedInvisibleWinnersResponse

Queries ranking well that the assistants do not cite.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | [optional] 
**platforms** | **List[str]** |  | [optional] 
**thresholds** | [**AmICitedInvisibleWinnerThresholdsResponse**](AmICitedInvisibleWinnerThresholdsResponse.md) |  | 
**coverage** | [**AmICitedInvisibleWinnerCoverageResponse**](AmICitedInvisibleWinnerCoverageResponse.md) |  | 
**independence_note** | **str** |  | 
**items** | [**List[AmICitedInvisibleWinnerRowResponse]**](AmICitedInvisibleWinnerRowResponse.md) |  | [optional] 
**total** | **int** |  | 
**sampled** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_invisible_winners_response import AmICitedInvisibleWinnersResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInvisibleWinnersResponse from a JSON string
am_i_cited_invisible_winners_response_instance = AmICitedInvisibleWinnersResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInvisibleWinnersResponse.to_json())

# convert the object into a dict
am_i_cited_invisible_winners_response_dict = am_i_cited_invisible_winners_response_instance.to_dict()
# create an instance of AmICitedInvisibleWinnersResponse from a dict
am_i_cited_invisible_winners_response_from_dict = AmICitedInvisibleWinnersResponse.from_dict(am_i_cited_invisible_winners_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


