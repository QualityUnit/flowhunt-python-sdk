# AmICitedSourceDomainSeries

Per-domain citation series over the shared date axis.  The most cited domains outside YouTube, LinkedIn, Reddit and ORG sites, which the source split already counts, so the two stack without overlap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | 
**label** | **str** |  | 
**is_you** | **bool** |  | 
**data** | **List[int]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_domain_series import AmICitedSourceDomainSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceDomainSeries from a JSON string
am_i_cited_source_domain_series_instance = AmICitedSourceDomainSeries.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceDomainSeries.to_json())

# convert the object into a dict
am_i_cited_source_domain_series_dict = am_i_cited_source_domain_series_instance.to_dict()
# create an instance of AmICitedSourceDomainSeries from a dict
am_i_cited_source_domain_series_from_dict = AmICitedSourceDomainSeries.from_dict(am_i_cited_source_domain_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


