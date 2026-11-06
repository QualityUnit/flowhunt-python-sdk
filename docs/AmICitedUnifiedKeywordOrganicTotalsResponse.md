# AmICitedUnifiedKeywordOrganicTotalsResponse

The filtered set's organic totals and, when comparing, their changes.  The GSC overview's shape, so both reports draw the same KPI strip.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AmICitedUnifiedKeywordOrganicMetricsResponse**](AmICitedUnifiedKeywordOrganicMetricsResponse.md) |  | 
**changes** | [**GSCMetricChangesResponse**](GSCMetricChangesResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_organic_totals_response import AmICitedUnifiedKeywordOrganicTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordOrganicTotalsResponse from a JSON string
am_i_cited_unified_keyword_organic_totals_response_instance = AmICitedUnifiedKeywordOrganicTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordOrganicTotalsResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_organic_totals_response_dict = am_i_cited_unified_keyword_organic_totals_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordOrganicTotalsResponse from a dict
am_i_cited_unified_keyword_organic_totals_response_from_dict = AmICitedUnifiedKeywordOrganicTotalsResponse.from_dict(am_i_cited_unified_keyword_organic_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


