# AmICitedInvisibleWinnerCoverageResponse

How many matched queries each gate held back, counted before paging.  What lets an empty report say why it is empty: no matched query at all, queries still short of ``min_runs``, or queries cited above ``max_citation_rate``. ``most_runs`` is the waiting query closest to the floor, and ``expected_ready_on`` estimates when it gets there from its prompts' schedules. Both are null when no query is waiting, and the date is null too when nothing will add runs (no runs yet, one-time prompts, or a report window that has closed or is too short to hold ``min_runs``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**matched_queries** | **int** |  | 
**below_run_floor** | **int** |  | 
**above_max_rate** | **int** |  | 
**most_runs** | **int** |  | [optional] 
**expected_ready_on** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_invisible_winner_coverage_response import AmICitedInvisibleWinnerCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInvisibleWinnerCoverageResponse from a JSON string
am_i_cited_invisible_winner_coverage_response_instance = AmICitedInvisibleWinnerCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInvisibleWinnerCoverageResponse.to_json())

# convert the object into a dict
am_i_cited_invisible_winner_coverage_response_dict = am_i_cited_invisible_winner_coverage_response_instance.to_dict()
# create an instance of AmICitedInvisibleWinnerCoverageResponse from a dict
am_i_cited_invisible_winner_coverage_response_from_dict = AmICitedInvisibleWinnerCoverageResponse.from_dict(am_i_cited_invisible_winner_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


