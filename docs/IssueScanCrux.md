# IssueScanCrux

Chrome UX Report p75 field data for the origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp_ms** | **int** |  | [optional] 
**inp_ms** | **int** |  | [optional] 
**cls** | **float** |  | [optional] 
**ttfb_ms** | **int** |  | [optional] 
**fcp_ms** | **int** |  | [optional] 
**has_field_data** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.issue_scan_crux import IssueScanCrux

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanCrux from a JSON string
issue_scan_crux_instance = IssueScanCrux.from_json(json)
# print the JSON string representation of the object
print(IssueScanCrux.to_json())

# convert the object into a dict
issue_scan_crux_dict = issue_scan_crux_instance.to_dict()
# create an instance of IssueScanCrux from a dict
issue_scan_crux_from_dict = IssueScanCrux.from_dict(issue_scan_crux_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


