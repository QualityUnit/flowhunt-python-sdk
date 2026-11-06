# AmICitedCitedPageSignalChange

One page signal before and after a content change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**before** | **float** |  | 
**after** | **float** |  | 
**title** | **str** | Resolve a readable title for the signal key. | [readonly] 

## Example

```python
from flowhunt.models.am_i_cited_cited_page_signal_change import AmICitedCitedPageSignalChange

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCitedPageSignalChange from a JSON string
am_i_cited_cited_page_signal_change_instance = AmICitedCitedPageSignalChange.from_json(json)
# print the JSON string representation of the object
print(AmICitedCitedPageSignalChange.to_json())

# convert the object into a dict
am_i_cited_cited_page_signal_change_dict = am_i_cited_cited_page_signal_change_instance.to_dict()
# create an instance of AmICitedCitedPageSignalChange from a dict
am_i_cited_cited_page_signal_change_from_dict = AmICitedCitedPageSignalChange.from_dict(am_i_cited_cited_page_signal_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


