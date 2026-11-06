# AmICitedAuthorityHostProviderPositionsResponse

Full-window position totals for one measured host and AI engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**provider** | **str** |  | 
**position_sum** | **int** |  | 
**citations** | **int** |  | 
**observed_date** | **date** |  | 
**is_self** | **bool** |  | [optional] [default to False]
**is_competitor** | **bool** |  | [optional] [default to False]
**authority_score** | **int** |  | 
**backlinks** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_authority_host_provider_positions_response import AmICitedAuthorityHostProviderPositionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityHostProviderPositionsResponse from a JSON string
am_i_cited_authority_host_provider_positions_response_instance = AmICitedAuthorityHostProviderPositionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityHostProviderPositionsResponse.to_json())

# convert the object into a dict
am_i_cited_authority_host_provider_positions_response_dict = am_i_cited_authority_host_provider_positions_response_instance.to_dict()
# create an instance of AmICitedAuthorityHostProviderPositionsResponse from a dict
am_i_cited_authority_host_provider_positions_response_from_dict = AmICitedAuthorityHostProviderPositionsResponse.from_dict(am_i_cited_authority_host_provider_positions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


