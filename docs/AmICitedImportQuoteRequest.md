# AmICitedImportQuoteRequest

The mapping to price, which does not have to exist yet.  Quoting takes the proposed property rather than reading a saved mapping because saving one is what starts the storage charges: the user sees the price while connecting is still only a proposal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration_id** | **str** |  | 
**external_account_id** | **str** |  | [optional] 
**external_account_ids** | **List[str]** |  | [optional] 
**external_property** | **str** |  | [optional] 
**lookback_days** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_import_quote_request import AmICitedImportQuoteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportQuoteRequest from a JSON string
am_i_cited_import_quote_request_instance = AmICitedImportQuoteRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportQuoteRequest.to_json())

# convert the object into a dict
am_i_cited_import_quote_request_dict = am_i_cited_import_quote_request_instance.to_dict()
# create an instance of AmICitedImportQuoteRequest from a dict
am_i_cited_import_quote_request_from_dict = AmICitedImportQuoteRequest.from_dict(am_i_cited_import_quote_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


