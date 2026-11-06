# AmICitedFingerprintResponse

Response schema for a single fingerprint record.  The raw ``fingerprint`` blob (Cloudflare clearance cookies / headers used to evade bot detection) is deliberately NOT exposed to clients — only health and identity metadata are returned. Surfacing the blob would let any caller replay another session's bot-evasion credentials.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fingerprint_id** | **str** |  | 
**workspace_id** | **str** |  | 
**provider** | **str** |  | 
**user_agent** | **str** |  | [optional] 
**accept_language** | **str** |  | [optional] 
**is_active** | **bool** |  | 
**success_count** | **int** |  | 
**failure_count** | **int** |  | 
**last_used_at** | **datetime** |  | [optional] 
**last_success_at** | **datetime** |  | [optional] 
**last_failure_at** | **datetime** |  | [optional] 
**last_challenge_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**total_uses** | **int** |  | 
**success_rate** | **float** |  | 
**health_score** | **float** |  | 
**needs_refresh** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_fingerprint_response import AmICitedFingerprintResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFingerprintResponse from a JSON string
am_i_cited_fingerprint_response_instance = AmICitedFingerprintResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedFingerprintResponse.to_json())

# convert the object into a dict
am_i_cited_fingerprint_response_dict = am_i_cited_fingerprint_response_instance.to_dict()
# create an instance of AmICitedFingerprintResponse from a dict
am_i_cited_fingerprint_response_from_dict = AmICitedFingerprintResponse.from_dict(am_i_cited_fingerprint_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


