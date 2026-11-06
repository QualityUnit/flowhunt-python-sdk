# AmICitedGA4CleansingDiagnosticsResponse

Diagnostics shown for one selected GA4 cleansing date range.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**totals_by_reason** | [**List[AmICitedGA4CleansingDiagnosticReasonResponse]**](AmICitedGA4CleansingDiagnosticReasonResponse.md) |  | 
**quarantined_count** | **int** |  | 
**rule_generation_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_diagnostics_response import AmICitedGA4CleansingDiagnosticsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingDiagnosticsResponse from a JSON string
am_i_cited_ga4_cleansing_diagnostics_response_instance = AmICitedGA4CleansingDiagnosticsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingDiagnosticsResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_diagnostics_response_dict = am_i_cited_ga4_cleansing_diagnostics_response_instance.to_dict()
# create an instance of AmICitedGA4CleansingDiagnosticsResponse from a dict
am_i_cited_ga4_cleansing_diagnostics_response_from_dict = AmICitedGA4CleansingDiagnosticsResponse.from_dict(am_i_cited_ga4_cleansing_diagnostics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


