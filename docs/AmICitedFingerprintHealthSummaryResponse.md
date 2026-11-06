# AmICitedFingerprintHealthSummaryResponse

Health-summary dashboard payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | 
**active** | **int** |  | 
**expired** | **int** |  | 
**average_health_score** | **float** |  | 
**recent_challenges_24h** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_fingerprint_health_summary_response import AmICitedFingerprintHealthSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFingerprintHealthSummaryResponse from a JSON string
am_i_cited_fingerprint_health_summary_response_instance = AmICitedFingerprintHealthSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedFingerprintHealthSummaryResponse.to_json())

# convert the object into a dict
am_i_cited_fingerprint_health_summary_response_dict = am_i_cited_fingerprint_health_summary_response_instance.to_dict()
# create an instance of AmICitedFingerprintHealthSummaryResponse from a dict
am_i_cited_fingerprint_health_summary_response_from_dict = AmICitedFingerprintHealthSummaryResponse.from_dict(am_i_cited_fingerprint_health_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


