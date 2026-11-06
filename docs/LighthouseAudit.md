# LighthouseAudit

One failed audit with bounded evidence safe for display and agents.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**title** | **str** |  | 
**description** | **str** |  | 
**display_value** | **str** |  | [optional] 
**score** | **float** |  | [optional] 
**savings_ms** | **float** |  | [optional] 
**savings_bytes** | **float** |  | [optional] 
**evidence** | **List[Dict[str, LighthouseAuditEvidenceInnerValue]]** |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_audit import LighthouseAudit

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseAudit from a JSON string
lighthouse_audit_instance = LighthouseAudit.from_json(json)
# print the JSON string representation of the object
print(LighthouseAudit.to_json())

# convert the object into a dict
lighthouse_audit_dict = lighthouse_audit_instance.to_dict()
# create an instance of LighthouseAudit from a dict
lighthouse_audit_from_dict = LighthouseAudit.from_dict(lighthouse_audit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


