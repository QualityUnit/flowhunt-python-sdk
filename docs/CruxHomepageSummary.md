# CruxHomepageSummary

CrUX summary card for a tracked domain's homepage/origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**coverage** | **str** |  | 
**requested_url** | **str** |  | 
**normalized_origin** | **str** |  | 
**score** | **float** |  | [optional] 
**core_web_vitals_pass** | **bool** |  | [optional] 
**metrics** | [**CruxHomepageMetrics**](CruxHomepageMetrics.md) |  | 
**collection_period** | **Dict[str, object]** |  | [optional] 

## Example

```python
from flowhunt.models.crux_homepage_summary import CruxHomepageSummary

# TODO update the JSON string below
json = "{}"
# create an instance of CruxHomepageSummary from a JSON string
crux_homepage_summary_instance = CruxHomepageSummary.from_json(json)
# print the JSON string representation of the object
print(CruxHomepageSummary.to_json())

# convert the object into a dict
crux_homepage_summary_dict = crux_homepage_summary_instance.to_dict()
# create an instance of CruxHomepageSummary from a dict
crux_homepage_summary_from_dict = CruxHomepageSummary.from_dict(crux_homepage_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


