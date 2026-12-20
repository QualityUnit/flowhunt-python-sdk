# LinkRiskReasonSchema

One finding behind a link-building rating (#11271).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**severity** | **str** |  | 
**value** | **float** | The number behind it: spam score, cluster size, subnets per referring domain, or monthly organic visits | [optional] 

## Example

```python
from flowhunt.models.link_risk_reason_schema import LinkRiskReasonSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRiskReasonSchema from a JSON string
link_risk_reason_schema_instance = LinkRiskReasonSchema.from_json(json)
# print the JSON string representation of the object
print(LinkRiskReasonSchema.to_json())

# convert the object into a dict
link_risk_reason_schema_dict = link_risk_reason_schema_instance.to_dict()
# create an instance of LinkRiskReasonSchema from a dict
link_risk_reason_schema_from_dict = LinkRiskReasonSchema.from_dict(link_risk_reason_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


