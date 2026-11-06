# AmICitedDecayRankPointResponse

One rank's measured click-through in both periods.  Measured, not fitted. Both lines dropping together while positions held is a market-level change — an AI Overview rollout, a new ad layout — and no per-row title rewrite recovers it. Null on a side with no impressions at that rank, because a rate of nought computed from nothing is not a rate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** |  | 
**current_ctr** | **float** |  | [optional] 
**prior_ctr** | **float** |  | [optional] 
**current_impressions** | **int** |  | 
**prior_impressions** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_decay_rank_point_response import AmICitedDecayRankPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayRankPointResponse from a JSON string
am_i_cited_decay_rank_point_response_instance = AmICitedDecayRankPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayRankPointResponse.to_json())

# convert the object into a dict
am_i_cited_decay_rank_point_response_dict = am_i_cited_decay_rank_point_response_instance.to_dict()
# create an instance of AmICitedDecayRankPointResponse from a dict
am_i_cited_decay_rank_point_response_from_dict = AmICitedDecayRankPointResponse.from_dict(am_i_cited_decay_rank_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


