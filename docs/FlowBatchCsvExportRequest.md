# FlowBatchCsvExportRequest

Body for the CSV export endpoint.  ``exclude_columns`` behaves exactly as in :class:`FlowBatchExportRequest`; there is no ``format`` here because the file format is the endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exclude_columns** | **List[str]** | Fieldnames to omit from the export; null exports all columns | [optional] 

## Example

```python
from flowhunt.models.flow_batch_csv_export_request import FlowBatchCsvExportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowBatchCsvExportRequest from a JSON string
flow_batch_csv_export_request_instance = FlowBatchCsvExportRequest.from_json(json)
# print the JSON string representation of the object
print(FlowBatchCsvExportRequest.to_json())

# convert the object into a dict
flow_batch_csv_export_request_dict = flow_batch_csv_export_request_instance.to_dict()
# create an instance of FlowBatchCsvExportRequest from a dict
flow_batch_csv_export_request_from_dict = FlowBatchCsvExportRequest.from_dict(flow_batch_csv_export_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


