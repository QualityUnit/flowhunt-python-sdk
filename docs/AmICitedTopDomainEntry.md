# AmICitedTopDomainEntry

A `(domain_name, mention_count)` pair for the top-domains panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | 
**mention_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_top_domain_entry import AmICitedTopDomainEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTopDomainEntry from a JSON string
am_i_cited_top_domain_entry_instance = AmICitedTopDomainEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedTopDomainEntry.to_json())

# convert the object into a dict
am_i_cited_top_domain_entry_dict = am_i_cited_top_domain_entry_instance.to_dict()
# create an instance of AmICitedTopDomainEntry from a dict
am_i_cited_top_domain_entry_from_dict = AmICitedTopDomainEntry.from_dict(am_i_cited_top_domain_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


