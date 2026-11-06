# MmmModelResult

Portable posterior-derived artifact; contains no executable serialization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **int** |  | [optional] [default to 1]
**engine** | **str** |  | [optional] [default to 'google-meridian']
**engine_version** | **str** |  | 
**model_version** | **str** |  | 
**trained_at** | **datetime** |  | 
**dataset_fingerprint** | **str** |  | 
**scope** | **str** |  | [optional] [default to 'national']
**purpose** | [**MmmPurpose**](MmmPurpose.md) |  | [optional] 
**experimental** | **bool** |  | [optional] [default to False]
**materially_sensitive** | **bool** |  | [optional] [default to False]
**currency** | **str** |  | 
**outcome** | **str** |  | 
**spend_window_start** | **date** |  | 
**spend_window_end** | **date** |  | 
**outcome_window_start** | **date** |  | 
**outcome_window_end** | **date** |  | 
**carryover_convention** | **str** |  | 
**assumptions** | **List[str]** |  | 
**diagnostics** | [**MmmDiagnostics**](MmmDiagnostics.md) |  | 
**prior** | [**MmmPriorMetadata**](MmmPriorMetadata.md) |  | [optional] 
**sensitivity** | [**MmmPriorSensitivity**](MmmPriorSensitivity.md) |  | [optional] 
**channel_metrics** | [**List[ChannelMetric]**](ChannelMetric.md) |  | 
**response_curves** | [**List[ChannelResponseCurve]**](ChannelResponseCurve.md) |  | 
**time_series** | [**List[MmmTimePoint]**](MmmTimePoint.md) |  | 
**channel_incremental_draws** | **Dict[str, List[float]]** |  | 
**weekly_channel_incremental_draws** | **Dict[str, Dict[str, List[float]]]** |  | 
**response_curve_draws** | **Dict[str, Dict[str, List[float]]]** |  | 

## Example

```python
from flowhunt.models.mmm_model_result import MmmModelResult

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelResult from a JSON string
mmm_model_result_instance = MmmModelResult.from_json(json)
# print the JSON string representation of the object
print(MmmModelResult.to_json())

# convert the object into a dict
mmm_model_result_dict = mmm_model_result_instance.to_dict()
# create an instance of MmmModelResult from a dict
mmm_model_result_from_dict = MmmModelResult.from_dict(mmm_model_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


