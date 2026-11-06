# AmICitedCompetitorSourcesResponse

One watched host's positioned AI citations, split by engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_self** | **bool** |  | [optional] [default to False]
**total** | **int** |  | 
**providers** | [**List[AmICitedProviderSourcesResponse]**](AmICitedProviderSourcesResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_sources_response import AmICitedCompetitorSourcesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorSourcesResponse from a JSON string
am_i_cited_competitor_sources_response_instance = AmICitedCompetitorSourcesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorSourcesResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_sources_response_dict = am_i_cited_competitor_sources_response_instance.to_dict()
# create an instance of AmICitedCompetitorSourcesResponse from a dict
am_i_cited_competitor_sources_response_from_dict = AmICitedCompetitorSourcesResponse.from_dict(am_i_cited_competitor_sources_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


