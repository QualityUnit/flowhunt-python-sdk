# AmICitedInverseGapRowResponse

One URL the assistants cite that the SERP does not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**citations** | **int** |  | 
**prompts** | **int** |  | 
**providers** | **List[str]** |  | [optional] 
**last_cited_at** | **datetime** |  | [optional] 
**position** | **float** |  | [optional] 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**previous_citations** | **int** |  | [optional] 
**citations_change** | **float** |  | [optional] 
**authority_score** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_inverse_gap_row_response import AmICitedInverseGapRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInverseGapRowResponse from a JSON string
am_i_cited_inverse_gap_row_response_instance = AmICitedInverseGapRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInverseGapRowResponse.to_json())

# convert the object into a dict
am_i_cited_inverse_gap_row_response_dict = am_i_cited_inverse_gap_row_response_instance.to_dict()
# create an instance of AmICitedInverseGapRowResponse from a dict
am_i_cited_inverse_gap_row_response_from_dict = AmICitedInverseGapRowResponse.from_dict(am_i_cited_inverse_gap_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


