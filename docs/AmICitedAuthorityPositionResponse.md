# AmICitedAuthorityPositionResponse

One AI citation of a measured host: the engine, the position, the host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**provider** | **str** |  | 
**position** | **int** |  | 
**observed_date** | **date** |  | 
**is_self** | **bool** |  | [optional] [default to False]
**is_competitor** | **bool** |  | [optional] [default to False]
**authority_score** | **int** |  | 
**backlinks** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_authority_position_response import AmICitedAuthorityPositionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityPositionResponse from a JSON string
am_i_cited_authority_position_response_instance = AmICitedAuthorityPositionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityPositionResponse.to_json())

# convert the object into a dict
am_i_cited_authority_position_response_dict = am_i_cited_authority_position_response_instance.to_dict()
# create an instance of AmICitedAuthorityPositionResponse from a dict
am_i_cited_authority_position_response_from_dict = AmICitedAuthorityPositionResponse.from_dict(am_i_cited_authority_position_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


