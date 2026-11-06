# AmICitedAuthorityPositionsResponse

AI-citation positions against host authority, and the rivals' counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedAuthorityCorrelationDateRangeResponse**](AmICitedAuthorityCorrelationDateRangeResponse.md) |  | 
**points** | [**List[AmICitedAuthorityPositionResponse]**](AmICitedAuthorityPositionResponse.md) |  | [optional] 
**hosts** | [**List[AmICitedAuthorityHostProviderPositionsResponse]**](AmICitedAuthorityHostProviderPositionsResponse.md) |  | [optional] 
**max_points** | **int** |  | 
**competitor_sources** | [**List[AmICitedCompetitorSourcesResponse]**](AmICitedCompetitorSourcesResponse.md) |  | [optional] 
**tracked_competitors** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_positions_response import AmICitedAuthorityPositionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityPositionsResponse from a JSON string
am_i_cited_authority_positions_response_instance = AmICitedAuthorityPositionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityPositionsResponse.to_json())

# convert the object into a dict
am_i_cited_authority_positions_response_dict = am_i_cited_authority_positions_response_instance.to_dict()
# create an instance of AmICitedAuthorityPositionsResponse from a dict
am_i_cited_authority_positions_response_from_dict = AmICitedAuthorityPositionsResponse.from_dict(am_i_cited_authority_positions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


