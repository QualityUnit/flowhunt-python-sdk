# AmICitedImportOptionResponse

One offered backfill window, priced against the property's own volume.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lookback_days** | **int** |  | 
**window_start** | **date** |  | 
**window_end** | **date** |  | 
**estimated_rows** | **int** |  | 
**estimated_rows_low** | **int** |  | 
**estimated_rows_high** | **int** |  | 
**cost_credits** | **float** |  | 
**credit_billing_basis** | **str** |  | 
**is_lower_bound** | **bool** |  | 
**is_full_history** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_import_option_response import AmICitedImportOptionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportOptionResponse from a JSON string
am_i_cited_import_option_response_instance = AmICitedImportOptionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportOptionResponse.to_json())

# convert the object into a dict
am_i_cited_import_option_response_dict = am_i_cited_import_option_response_instance.to_dict()
# create an instance of AmICitedImportOptionResponse from a dict
am_i_cited_import_option_response_from_dict = AmICitedImportOptionResponse.from_dict(am_i_cited_import_option_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


