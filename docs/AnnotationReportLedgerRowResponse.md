# AnnotationReportLedgerRowResponse

Represent append-only evidence for one annotation expectation checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**expectation_id** | **str** |  | 
**checkpoint_id** | **str** |  | 
**evaluation_id** | **str** |  | 
**event_date** | **date** |  | 
**evaluate_on** | **date** |  | 
**title** | **str** |  | 
**category** | **str** |  | 
**creator** | **str** |  | 
**scope_type** | **str** |  | 
**scope_label** | **str** |  | 
**metric_key** | **str** |  | 
**metric_label** | **str** |  | 
**channel** | **str** |  | 
**unit** | **str** |  | 
**condition** | **str** |  | 
**baseline_start** | **date** |  | 
**baseline_end** | **date** |  | 
**post_start** | **date** |  | 
**post_end** | **date** |  | 
**baseline_value** | [**BaselineValue**](BaselineValue.md) |  | 
**post_value** | [**PostValue**](PostValue.md) |  | 
**delta_absolute** | [**DeltaAbsolute**](DeltaAbsolute.md) |  | 
**delta_percent** | [**DeltaPercent**](DeltaPercent.md) |  | 
**reference_delta_percent** | [**ReferenceDeltaPercent**](ReferenceDeltaPercent.md) |  | 
**net_delta_percent** | [**NetDeltaPercent**](NetDeltaPercent.md) |  | 
**checkpoint_status** | **str** |  | 
**automatic_verdict** | **str** |  | 
**final_verdict** | **str** |  | 
**override_reason** | **str** |  | 
**override_actor** | **str** |  | 
**inconclusive_reason** | **str** |  | 
**method_version** | **int** |  | 
**sample_size** | **int** |  | 
**currency_code** | **str** |  | 
**production_cost_micros** | **int** |  | 
**cost_currency_code** | **str** |  | 
**reference_scope** | **str** |  | 
**daily_series** | [**List[AnnotationReportDailyPointResponse]**](AnnotationReportDailyPointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_report_ledger_row_response import AnnotationReportLedgerRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationReportLedgerRowResponse from a JSON string
annotation_report_ledger_row_response_instance = AnnotationReportLedgerRowResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationReportLedgerRowResponse.to_json())

# convert the object into a dict
annotation_report_ledger_row_response_dict = annotation_report_ledger_row_response_instance.to_dict()
# create an instance of AnnotationReportLedgerRowResponse from a dict
annotation_report_ledger_row_response_from_dict = AnnotationReportLedgerRowResponse.from_dict(annotation_report_ledger_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


