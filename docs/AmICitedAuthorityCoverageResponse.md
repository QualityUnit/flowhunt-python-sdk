# AmICitedAuthorityCoverageResponse

How much of the ranking set the charts are drawn on.  On every response rather than in a detail panel. We measure the domains customers track and the competitors they named, not the web, so the hosts with a score skew strong and a coefficient read off them overstates how much authority matters. A sparse sample has to read as sparse.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ranked_hosts** | **int** |  | 
**measured_hosts** | **int** |  | 
**measured_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_coverage_response import AmICitedAuthorityCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityCoverageResponse from a JSON string
am_i_cited_authority_coverage_response_instance = AmICitedAuthorityCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityCoverageResponse.to_json())

# convert the object into a dict
am_i_cited_authority_coverage_response_dict = am_i_cited_authority_coverage_response_instance.to_dict()
# create an instance of AmICitedAuthorityCoverageResponse from a dict
am_i_cited_authority_coverage_response_from_dict = AmICitedAuthorityCoverageResponse.from_dict(am_i_cited_authority_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


