# AmICitedDataHealthRecheckResponse

Whether a health recheck was queued and how many dates need it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**queued** | **bool** |  | 
**already_running** | **bool** |  | 
**dates** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_data_health_recheck_response import AmICitedDataHealthRecheckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDataHealthRecheckResponse from a JSON string
am_i_cited_data_health_recheck_response_instance = AmICitedDataHealthRecheckResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDataHealthRecheckResponse.to_json())

# convert the object into a dict
am_i_cited_data_health_recheck_response_dict = am_i_cited_data_health_recheck_response_instance.to_dict()
# create an instance of AmICitedDataHealthRecheckResponse from a dict
am_i_cited_data_health_recheck_response_from_dict = AmICitedDataHealthRecheckResponse.from_dict(am_i_cited_data_health_recheck_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


