# AmICitedCompetitorCandidatesResponse

Untracked competitors from co-citation in AI answers (#9844).  Listed from the first answer that names a brand (#10556); ``answers`` is how many answers in the window named one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answers** | **int** |  | 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**candidates** | [**List[AmICitedCompetitorCandidate]**](AmICitedCompetitorCandidate.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_competitor_candidates_response import AmICitedCompetitorCandidatesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorCandidatesResponse from a JSON string
am_i_cited_competitor_candidates_response_instance = AmICitedCompetitorCandidatesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorCandidatesResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_candidates_response_dict = am_i_cited_competitor_candidates_response_instance.to_dict()
# create an instance of AmICitedCompetitorCandidatesResponse from a dict
am_i_cited_competitor_candidates_response_from_dict = AmICitedCompetitorCandidatesResponse.from_dict(am_i_cited_competitor_candidates_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


