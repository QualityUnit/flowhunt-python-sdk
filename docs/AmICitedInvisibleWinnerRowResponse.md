# AmICitedInvisibleWinnerRowResponse

One query we win organically and lose in the assistants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **str** |  | 
**keyword_raw** | **str** |  | 
**position** | **float** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**prompts** | [**List[AmICitedMatchedPromptResponse]**](AmICitedMatchedPromptResponse.md) |  | [optional] 
**runs** | **int** |  | 
**cited_runs** | **int** |  | 
**citation_rate** | **float** |  | [optional] 
**citation_rate_low** | **float** |  | [optional] 
**citation_rate_high** | **float** |  | [optional] 
**sufficient_runs** | **bool** |  | 
**previous_citation_rate** | **float** |  | [optional] 
**citation_rate_change** | **float** |  | [optional] 
**by_provider** | [**List[AmICitedProviderCitationRateResponse]**](AmICitedProviderCitationRateResponse.md) |  | [optional] 
**competitors** | [**List[AmICitedCompetitorCitationResponse]**](AmICitedCompetitorCitationResponse.md) |  | [optional] 
**readiness** | [**AmICitedPageReadinessResponse**](AmICitedPageReadinessResponse.md) |  | 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_invisible_winner_row_response import AmICitedInvisibleWinnerRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInvisibleWinnerRowResponse from a JSON string
am_i_cited_invisible_winner_row_response_instance = AmICitedInvisibleWinnerRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInvisibleWinnerRowResponse.to_json())

# convert the object into a dict
am_i_cited_invisible_winner_row_response_dict = am_i_cited_invisible_winner_row_response_instance.to_dict()
# create an instance of AmICitedInvisibleWinnerRowResponse from a dict
am_i_cited_invisible_winner_row_response_from_dict = AmICitedInvisibleWinnerRowResponse.from_dict(am_i_cited_invisible_winner_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


