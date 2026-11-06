# AnnotationReportLedgerResponse

Represent one SQL-paginated immutable annotation ledger page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AnnotationReportLedgerRowResponse]**](AnnotationReportLedgerRowResponse.md) |  | 
**total** | **int** |  | 
**page** | **int** |  | 
**page_size** | **int** |  | 

## Example

```python
from flowhunt.models.annotation_report_ledger_response import AnnotationReportLedgerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationReportLedgerResponse from a JSON string
annotation_report_ledger_response_instance = AnnotationReportLedgerResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationReportLedgerResponse.to_json())

# convert the object into a dict
annotation_report_ledger_response_dict = annotation_report_ledger_response_instance.to_dict()
# create an instance of AnnotationReportLedgerResponse from a dict
annotation_report_ledger_response_from_dict = AnnotationReportLedgerResponse.from_dict(annotation_report_ledger_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


