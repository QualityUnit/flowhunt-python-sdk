# AmICitedSiteHealthRunRequest

Start a free Website Health Check for a site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **str** | Domain or URL to check, e.g. &#39;flowhunt.io&#39; or &#39;https://flowhunt.io&#39;. | 

## Example

```python
from flowhunt.models.am_i_cited_site_health_run_request import AmICitedSiteHealthRunRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSiteHealthRunRequest from a JSON string
am_i_cited_site_health_run_request_instance = AmICitedSiteHealthRunRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedSiteHealthRunRequest.to_json())

# convert the object into a dict
am_i_cited_site_health_run_request_dict = am_i_cited_site_health_run_request_instance.to_dict()
# create an instance of AmICitedSiteHealthRunRequest from a dict
am_i_cited_site_health_run_request_from_dict = AmICitedSiteHealthRunRequest.from_dict(am_i_cited_site_health_run_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


