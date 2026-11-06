# FlowBatchExportRequest

Body for the ZIP export endpoint.  ``exclude_columns`` optionally drops a caller-chosen subset of column keys/headers (input column keys, ``status``, structured-output field headers, ``output_artefacts``, ``error``) from the export. It is a deny list rather than an allow list because the column picker derives its choices from only the rows loaded in the UI (a possible subset of the batch); excluding the columns the user unticked keeps any column the picker never showed in the delivered file. Omitting it exports every column. ``format`` selects the tabular file inside the bundle (CSV or XLSX).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exclude_columns** | **List[str]** | Fieldnames to omit from the export; null exports all columns | [optional] 
**format** | **str** | Tabular file format inside the ZIP bundle | [optional] [default to 'csv']

## Example

```python
from flowhunt.models.flow_batch_export_request import FlowBatchExportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowBatchExportRequest from a JSON string
flow_batch_export_request_instance = FlowBatchExportRequest.from_json(json)
# print the JSON string representation of the object
print(FlowBatchExportRequest.to_json())

# convert the object into a dict
flow_batch_export_request_dict = flow_batch_export_request_instance.to_dict()
# create an instance of FlowBatchExportRequest from a dict
flow_batch_export_request_from_dict = FlowBatchExportRequest.from_dict(flow_batch_export_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


