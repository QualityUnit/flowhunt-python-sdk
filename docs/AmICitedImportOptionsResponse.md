# AmICitedImportOptionsResponse

Every offered window, plus where the volume behind them came from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**options** | [**List[AmICitedImportOptionResponse]**](AmICitedImportOptionResponse.md) |  | 
**warehouse_credits_per_day** | **float** |  | 
**observed_rows_per_day** | **float** |  | 
**measured** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_import_options_response import AmICitedImportOptionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportOptionsResponse from a JSON string
am_i_cited_import_options_response_instance = AmICitedImportOptionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportOptionsResponse.to_json())

# convert the object into a dict
am_i_cited_import_options_response_dict = am_i_cited_import_options_response_instance.to_dict()
# create an instance of AmICitedImportOptionsResponse from a dict
am_i_cited_import_options_response_from_dict = AmICitedImportOptionsResponse.from_dict(am_i_cited_import_options_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


