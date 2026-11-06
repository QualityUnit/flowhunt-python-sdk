# TechnicalHealthSchema

Latest SSL / DNS / domain-registration snapshot for a monitor.  An empty ``domain_expires_at`` has two readings and the two flags tell them apart. ``domain_registration_data_available`` False means the registry publishes nothing over RDAP. ``domain_not_found`` True means the registry does publish and has no record of this host, so the host is unregistered or misspelled. Both default to the pre-existing reading so snapshots stored before the flags existed keep their meaning.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**checked_at** | **datetime** |  | 
**ssl_ok** | **bool** |  | [optional] 
**ssl_expires_at** | **datetime** |  | [optional] 
**ssl_days_remaining** | **int** |  | [optional] 
**ssl_issuer** | **str** |  | [optional] 
**ssl_error** | **str** |  | [optional] 
**dns_ok** | **bool** |  | [optional] 
**dns_addresses** | **List[str]** |  | [optional] 
**dns_error** | **str** |  | [optional] 
**domain_expires_at** | **datetime** |  | [optional] 
**domain_days_remaining** | **int** |  | [optional] 
**domain_registrar** | **str** |  | [optional] 
**domain_error** | **str** |  | [optional] 
**domain_registration_data_available** | **bool** |  | [optional] [default to True]
**domain_not_found** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.technical_health_schema import TechnicalHealthSchema

# TODO update the JSON string below
json = "{}"
# create an instance of TechnicalHealthSchema from a JSON string
technical_health_schema_instance = TechnicalHealthSchema.from_json(json)
# print the JSON string representation of the object
print(TechnicalHealthSchema.to_json())

# convert the object into a dict
technical_health_schema_dict = technical_health_schema_instance.to_dict()
# create an instance of TechnicalHealthSchema from a dict
technical_health_schema_from_dict = TechnicalHealthSchema.from_dict(technical_health_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


