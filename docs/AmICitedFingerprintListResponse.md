# AmICitedFingerprintListResponse

List wrapper for fingerprint records.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fingerprints** | [**List[AmICitedFingerprintResponse]**](AmICitedFingerprintResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_fingerprint_list_response import AmICitedFingerprintListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFingerprintListResponse from a JSON string
am_i_cited_fingerprint_list_response_instance = AmICitedFingerprintListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedFingerprintListResponse.to_json())

# convert the object into a dict
am_i_cited_fingerprint_list_response_dict = am_i_cited_fingerprint_list_response_instance.to_dict()
# create an instance of AmICitedFingerprintListResponse from a dict
am_i_cited_fingerprint_list_response_from_dict = AmICitedFingerprintListResponse.from_dict(am_i_cited_fingerprint_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


