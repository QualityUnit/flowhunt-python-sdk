# NetworkDomainSchema

One domain of the partner network and who it belongs to now.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | 
**own** | **bool** | One of the AmICited domain&#39;s own hosts | 
**partners** | [**List[PartnerRefSchema]**](PartnerRefSchema.md) | Partners offering the domain; it is drawn under the first | [optional] 
**scanned** | **bool** | False for a domain added to a partner after the last scan | 
**profile** | [**DomainProfileSchema**](DomainProfileSchema.md) | Link and traffic figures read with the scan | [optional] 
**swaps_with_you** | **bool** | The AmICited domain and this one link both ways | [optional] [default to False]
**risk** | [**LinkRiskSchema**](LinkRiskSchema.md) | Empty for the AmICited domain&#39;s own hosts | [optional] 

## Example

```python
from flowhunt.models.network_domain_schema import NetworkDomainSchema

# TODO update the JSON string below
json = "{}"
# create an instance of NetworkDomainSchema from a JSON string
network_domain_schema_instance = NetworkDomainSchema.from_json(json)
# print the JSON string representation of the object
print(NetworkDomainSchema.to_json())

# convert the object into a dict
network_domain_schema_dict = network_domain_schema_instance.to_dict()
# create an instance of NetworkDomainSchema from a dict
network_domain_schema_from_dict = NetworkDomainSchema.from_dict(network_domain_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


