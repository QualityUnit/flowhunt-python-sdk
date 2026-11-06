# AmICitedWaterfallContributorResponse

One query, page or directory's share of its bucket's change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **str** |  | 
**current_clicks** | **int** |  | 
**prior_clicks** | **int** |  | 
**delta_clicks** | **int** |  | 
**current_impressions** | **int** |  | 
**prior_impressions** | **int** |  | 
**is_brand** | **bool** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_waterfall_contributor_response import AmICitedWaterfallContributorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWaterfallContributorResponse from a JSON string
am_i_cited_waterfall_contributor_response_instance = AmICitedWaterfallContributorResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWaterfallContributorResponse.to_json())

# convert the object into a dict
am_i_cited_waterfall_contributor_response_dict = am_i_cited_waterfall_contributor_response_instance.to_dict()
# create an instance of AmICitedWaterfallContributorResponse from a dict
am_i_cited_waterfall_contributor_response_from_dict = AmICitedWaterfallContributorResponse.from_dict(am_i_cited_waterfall_contributor_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


