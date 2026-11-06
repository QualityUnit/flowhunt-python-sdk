# AmICitedUnifiedOrganicResponse

One search engine's organic contribution to a unified keyword row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**average_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_organic_response import AmICitedUnifiedOrganicResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedOrganicResponse from a JSON string
am_i_cited_unified_organic_response_instance = AmICitedUnifiedOrganicResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedOrganicResponse.to_json())

# convert the object into a dict
am_i_cited_unified_organic_response_dict = am_i_cited_unified_organic_response_instance.to_dict()
# create an instance of AmICitedUnifiedOrganicResponse from a dict
am_i_cited_unified_organic_response_from_dict = AmICitedUnifiedOrganicResponse.from_dict(am_i_cited_unified_organic_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


