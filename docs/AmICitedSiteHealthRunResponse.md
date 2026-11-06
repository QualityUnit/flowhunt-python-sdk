# AmICitedSiteHealthRunResponse

A free Website Health Check — the same shape while running and once done.  ``phase`` is what the client renders as the progress readout while ``report`` fills in one pillar at a time; ``report`` is the same document throughout, just more complete on each poll.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**workspace_id** | **str** |  | 
**target** | **str** |  | 
**status** | **str** |  | 
**phase** | **str** |  | 
**report** | [**SiteHealthReportSchema**](SiteHealthReportSchema.md) |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_site_health_run_response import AmICitedSiteHealthRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSiteHealthRunResponse from a JSON string
am_i_cited_site_health_run_response_instance = AmICitedSiteHealthRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSiteHealthRunResponse.to_json())

# convert the object into a dict
am_i_cited_site_health_run_response_dict = am_i_cited_site_health_run_response_instance.to_dict()
# create an instance of AmICitedSiteHealthRunResponse from a dict
am_i_cited_site_health_run_response_from_dict = AmICitedSiteHealthRunResponse.from_dict(am_i_cited_site_health_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


