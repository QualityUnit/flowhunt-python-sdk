# TlsCertificateSchema

TLS certificate details for the reviewed homepage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_at** | **datetime** |  | [optional] 
**days_remaining** | **int** |  | [optional] 
**issuer** | **str** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.tls_certificate_schema import TlsCertificateSchema

# TODO update the JSON string below
json = "{}"
# create an instance of TlsCertificateSchema from a JSON string
tls_certificate_schema_instance = TlsCertificateSchema.from_json(json)
# print the JSON string representation of the object
print(TlsCertificateSchema.to_json())

# convert the object into a dict
tls_certificate_schema_dict = tls_certificate_schema_instance.to_dict()
# create an instance of TlsCertificateSchema from a dict
tls_certificate_schema_from_dict = TlsCertificateSchema.from_dict(tls_certificate_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


