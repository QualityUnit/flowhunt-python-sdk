# AmICitedAuthorityHostResponse

One measured host: it ranked in the window and carries an authority score.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_self** | **bool** |  | [optional] [default to False]
**is_competitor** | **bool** |  | [optional] [default to False]
**best_position** | **int** |  | 
**appearances** | **int** |  | 
**average_position** | **float** |  | 
**weighted_position** | **float** |  | [optional] 
**weighted_appearances** | **int** |  | 
**authority_score** | **int** |  | 
**backlinks** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**snapshot_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_authority_host_response import AmICitedAuthorityHostResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityHostResponse from a JSON string
am_i_cited_authority_host_response_instance = AmICitedAuthorityHostResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityHostResponse.to_json())

# convert the object into a dict
am_i_cited_authority_host_response_dict = am_i_cited_authority_host_response_instance.to_dict()
# create an instance of AmICitedAuthorityHostResponse from a dict
am_i_cited_authority_host_response_from_dict = AmICitedAuthorityHostResponse.from_dict(am_i_cited_authority_host_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


