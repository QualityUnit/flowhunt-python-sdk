# AmICitedAuthorityHistoryPointResponse

One reading of the connected domain, on the day it was taken.  Only the days the vendor was actually asked. No carry-forward between them: a trend drawn through quarterly readings should show four points a year, not 365 copies of four numbers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**snapshot_date** | **date** |  | 
**authority_score** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**backlinks** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_authority_history_point_response import AmICitedAuthorityHistoryPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityHistoryPointResponse from a JSON string
am_i_cited_authority_history_point_response_instance = AmICitedAuthorityHistoryPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityHistoryPointResponse.to_json())

# convert the object into a dict
am_i_cited_authority_history_point_response_dict = am_i_cited_authority_history_point_response_instance.to_dict()
# create an instance of AmICitedAuthorityHistoryPointResponse from a dict
am_i_cited_authority_history_point_response_from_dict = AmICitedAuthorityHistoryPointResponse.from_dict(am_i_cited_authority_history_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


