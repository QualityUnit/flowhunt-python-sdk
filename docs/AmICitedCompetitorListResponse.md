# AmICitedCompetitorListResponse

Response payload for a list of AmICited competitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitors** | [**List[AmICitedCompetitorResponse]**](AmICitedCompetitorResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_competitor_list_response import AmICitedCompetitorListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorListResponse from a JSON string
am_i_cited_competitor_list_response_instance = AmICitedCompetitorListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorListResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_list_response_dict = am_i_cited_competitor_list_response_instance.to_dict()
# create an instance of AmICitedCompetitorListResponse from a dict
am_i_cited_competitor_list_response_from_dict = AmICitedCompetitorListResponse.from_dict(am_i_cited_competitor_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


