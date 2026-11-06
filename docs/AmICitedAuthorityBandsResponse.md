# AmICitedAuthorityBandsResponse

Every band each axis can assign, lowest first.  Carried so the heatmaps draw a complete axis: cells no host fell into are absent from the data, and a band nobody is in is a finding rather than a row to skip.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **List[str]** |  | [optional] 
**authority** | **List[str]** |  | [optional] 
**backlinks** | **List[str]** |  | [optional] 
**referring_domains** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_authority_bands_response import AmICitedAuthorityBandsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityBandsResponse from a JSON string
am_i_cited_authority_bands_response_instance = AmICitedAuthorityBandsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityBandsResponse.to_json())

# convert the object into a dict
am_i_cited_authority_bands_response_dict = am_i_cited_authority_bands_response_instance.to_dict()
# create an instance of AmICitedAuthorityBandsResponse from a dict
am_i_cited_authority_bands_response_from_dict = AmICitedAuthorityBandsResponse.from_dict(am_i_cited_authority_bands_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


