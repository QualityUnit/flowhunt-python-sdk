# DomainProfileSchema

Link and traffic figures of one domain, read with the network scan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spam_score** | **int** |  | [optional] 
**rank** | **int** |  | [optional] 
**referring_main_domains** | **int** |  | [optional] 
**referring_subnets** | **int** |  | [optional] 
**organic_etv** | **float** | Estimated monthly organic visits | [optional] 

## Example

```python
from flowhunt.models.domain_profile_schema import DomainProfileSchema

# TODO update the JSON string below
json = "{}"
# create an instance of DomainProfileSchema from a JSON string
domain_profile_schema_instance = DomainProfileSchema.from_json(json)
# print the JSON string representation of the object
print(DomainProfileSchema.to_json())

# convert the object into a dict
domain_profile_schema_dict = domain_profile_schema_instance.to_dict()
# create an instance of DomainProfileSchema from a dict
domain_profile_schema_from_dict = DomainProfileSchema.from_dict(domain_profile_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


