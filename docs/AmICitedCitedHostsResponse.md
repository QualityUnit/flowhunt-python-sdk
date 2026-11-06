# AmICitedCitedHostsResponse

Cited hosts matching a search, most cited first; names only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hosts** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_cited_hosts_response import AmICitedCitedHostsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCitedHostsResponse from a JSON string
am_i_cited_cited_hosts_response_instance = AmICitedCitedHostsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCitedHostsResponse.to_json())

# convert the object into a dict
am_i_cited_cited_hosts_response_dict = am_i_cited_cited_hosts_response_instance.to_dict()
# create an instance of AmICitedCitedHostsResponse from a dict
am_i_cited_cited_hosts_response_from_dict = AmICitedCitedHostsResponse.from_dict(am_i_cited_cited_hosts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


