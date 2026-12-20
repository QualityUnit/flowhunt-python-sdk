# LinkRiskSchema

Whether a domain is safe to take links from, and why (#11271).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **str** |  | 
**reasons** | [**List[LinkRiskReasonSchema]**](LinkRiskReasonSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_risk_schema import LinkRiskSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRiskSchema from a JSON string
link_risk_schema_instance = LinkRiskSchema.from_json(json)
# print the JSON string representation of the object
print(LinkRiskSchema.to_json())

# convert the object into a dict
link_risk_schema_dict = link_risk_schema_instance.to_dict()
# create an instance of LinkRiskSchema from a dict
link_risk_schema_from_dict = LinkRiskSchema.from_dict(link_risk_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


