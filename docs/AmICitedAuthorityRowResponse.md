# AmICitedAuthorityRowResponse

One target's authority as the store last had it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | [**AuthorityScope**](AuthorityScope.md) |  | 
**target** | **str** |  | 
**is_self** | **bool** |  | 
**competitor_id** | **str** |  | [optional] 
**competitor_name** | **str** |  | [optional] 
**snapshot_date** | **date** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**backlinks** | **int** |  | [optional] 
**authority_score** | **int** |  | [optional] 
**new_referring_domains** | **int** |  | [optional] 
**lost_referring_domains** | **int** |  | [optional] 
**previous_authority_score** | **int** |  | [optional] 
**authority_score_change** | **float** |  | [optional] 
**carried_forward** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_row_response import AmICitedAuthorityRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityRowResponse from a JSON string
am_i_cited_authority_row_response_instance = AmICitedAuthorityRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityRowResponse.to_json())

# convert the object into a dict
am_i_cited_authority_row_response_dict = am_i_cited_authority_row_response_instance.to_dict()
# create an instance of AmICitedAuthorityRowResponse from a dict
am_i_cited_authority_row_response_from_dict = AmICitedAuthorityRowResponse.from_dict(am_i_cited_authority_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


