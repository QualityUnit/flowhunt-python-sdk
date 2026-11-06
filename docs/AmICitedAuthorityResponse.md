# AmICitedAuthorityResponse

The domain, its pages and its competitors, one authority row each.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedAuthorityDateRangeResponse**](AmICitedAuthorityDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedAuthorityDateRangeResponse**](AmICitedAuthorityDateRangeResponse.md) |  | [optional] 
**state** | [**AuthorityState**](AuthorityState.md) |  | 
**last_refreshed_at** | **datetime** |  | [optional] 
**items** | [**List[AmICitedAuthorityRowResponse]**](AmICitedAuthorityRowResponse.md) |  | [optional] 
**total** | **int** |  | 
**history** | [**List[AmICitedAuthorityHistoryPointResponse]**](AmICitedAuthorityHistoryPointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_authority_response import AmICitedAuthorityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityResponse from a JSON string
am_i_cited_authority_response_instance = AmICitedAuthorityResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityResponse.to_json())

# convert the object into a dict
am_i_cited_authority_response_dict = am_i_cited_authority_response_instance.to_dict()
# create an instance of AmICitedAuthorityResponse from a dict
am_i_cited_authority_response_from_dict = AmICitedAuthorityResponse.from_dict(am_i_cited_authority_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


