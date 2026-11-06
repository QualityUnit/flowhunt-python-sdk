# AmICitedFingerprintCreateRequest

Request schema to create a new fingerprint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**fingerprint** | **Dict[str, object]** |  | 
**user_agent** | **str** |  | [optional] 
**accept_language** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_fingerprint_create_request import AmICitedFingerprintCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFingerprintCreateRequest from a JSON string
am_i_cited_fingerprint_create_request_instance = AmICitedFingerprintCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedFingerprintCreateRequest.to_json())

# convert the object into a dict
am_i_cited_fingerprint_create_request_dict = am_i_cited_fingerprint_create_request_instance.to_dict()
# create an instance of AmICitedFingerprintCreateRequest from a dict
am_i_cited_fingerprint_create_request_from_dict = AmICitedFingerprintCreateRequest.from_dict(am_i_cited_fingerprint_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


