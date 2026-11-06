# AmICitedImportQuoteResponse

A priced, time-limited offer to run one historical import.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quote_id** | **str** |  | 
**platform** | **str** |  | 
**window_start** | **date** |  | 
**window_end** | **date** |  | 
**estimated_rows** | **int** |  | 
**estimated_rows_low** | **int** |  | 
**estimated_rows_high** | **int** |  | 
**measured** | **bool** |  | [optional] 
**is_lower_bound** | **bool** |  | [optional] 
**cost_credits** | **float** |  | 
**credit_billing_basis** | **str** |  | 
**max_rows_per_run** | **int** |  | 
**estimated_runs** | **int** |  | 
**expires_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_import_quote_response import AmICitedImportQuoteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportQuoteResponse from a JSON string
am_i_cited_import_quote_response_instance = AmICitedImportQuoteResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportQuoteResponse.to_json())

# convert the object into a dict
am_i_cited_import_quote_response_dict = am_i_cited_import_quote_response_instance.to_dict()
# create an instance of AmICitedImportQuoteResponse from a dict
am_i_cited_import_quote_response_from_dict = AmICitedImportQuoteResponse.from_dict(am_i_cited_import_quote_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


