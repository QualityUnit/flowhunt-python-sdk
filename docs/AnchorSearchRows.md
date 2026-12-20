# AnchorSearchRows

Requested result page with its full materialized row count.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | [optional] [default to 0]
**page** | **int** |  | [optional] [default to 1]
**page_size** | **int** |  | [optional] [default to 25]
**items** | [**List[AnchorSearchRow]**](AnchorSearchRow.md) |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_rows import AnchorSearchRows

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchRows from a JSON string
anchor_search_rows_instance = AnchorSearchRows.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchRows.to_json())

# convert the object into a dict
anchor_search_rows_dict = anchor_search_rows_instance.to_dict()
# create an instance of AnchorSearchRows from a dict
anchor_search_rows_from_dict = AnchorSearchRows.from_dict(anchor_search_rows_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


