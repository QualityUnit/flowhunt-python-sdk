# DomainRegistrationSchema

RDAP registration details for the reviewed homepage's domain.  ``registration_data_available`` False means the registry publishes nothing over RDAP, which is why only ``host`` is filled in and ``error`` is not set. ``not_found`` True means the registry does publish, and has no record of this domain: it is unregistered or misspelled. Both default to the pre-existing reading so reviews stored before the flags existed keep rendering as they do today.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | [optional] 
**expires_at** | **datetime** |  | [optional] 
**days_remaining** | **int** |  | [optional] 
**registrar** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**registration_data_available** | **bool** |  | [optional] [default to True]
**not_found** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.domain_registration_schema import DomainRegistrationSchema

# TODO update the JSON string below
json = "{}"
# create an instance of DomainRegistrationSchema from a JSON string
domain_registration_schema_instance = DomainRegistrationSchema.from_json(json)
# print the JSON string representation of the object
print(DomainRegistrationSchema.to_json())

# convert the object into a dict
domain_registration_schema_dict = domain_registration_schema_instance.to_dict()
# create an instance of DomainRegistrationSchema from a dict
domain_registration_schema_from_dict = DomainRegistrationSchema.from_dict(domain_registration_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


