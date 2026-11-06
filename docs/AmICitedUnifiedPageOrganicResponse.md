# AmICitedUnifiedPageOrganicResponse

One search engine's organic contribution to a landing-page row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**best_position** | **float** |  | 
**weighted_position** | **float** |  | [optional] 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**pages** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_page_organic_response import AmICitedUnifiedPageOrganicResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPageOrganicResponse from a JSON string
am_i_cited_unified_page_organic_response_instance = AmICitedUnifiedPageOrganicResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPageOrganicResponse.to_json())

# convert the object into a dict
am_i_cited_unified_page_organic_response_dict = am_i_cited_unified_page_organic_response_instance.to_dict()
# create an instance of AmICitedUnifiedPageOrganicResponse from a dict
am_i_cited_unified_page_organic_response_from_dict = AmICitedUnifiedPageOrganicResponse.from_dict(am_i_cited_unified_page_organic_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


