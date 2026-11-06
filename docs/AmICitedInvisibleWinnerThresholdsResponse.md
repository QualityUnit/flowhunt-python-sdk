# AmICitedInvisibleWinnerThresholdsResponse

What the report selected on.  Echoed because none of it is recoverable from the rows: a list filtered at position 3 looks exactly like one filtered at 10, and a reader cannot otherwise tell a report that found nothing from one whose floor was too high.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_position** | **float** |  | 
**min_impressions** | **int** |  | 
**max_citation_rate** | **float** |  | 
**min_runs** | **int** |  | 
**include_low_confidence** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_invisible_winner_thresholds_response import AmICitedInvisibleWinnerThresholdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInvisibleWinnerThresholdsResponse from a JSON string
am_i_cited_invisible_winner_thresholds_response_instance = AmICitedInvisibleWinnerThresholdsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInvisibleWinnerThresholdsResponse.to_json())

# convert the object into a dict
am_i_cited_invisible_winner_thresholds_response_dict = am_i_cited_invisible_winner_thresholds_response_instance.to_dict()
# create an instance of AmICitedInvisibleWinnerThresholdsResponse from a dict
am_i_cited_invisible_winner_thresholds_response_from_dict = AmICitedInvisibleWinnerThresholdsResponse.from_dict(am_i_cited_invisible_winner_thresholds_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


