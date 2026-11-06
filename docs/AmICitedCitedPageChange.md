# AmICitedCitedPageChange

A content change on a cited competitor page, between two measurements.  The page is re-checked about monthly, so the change happened after ``previous_measured_at`` and on or before ``measured_at``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**previous_measured_at** | **datetime** |  | 
**measured_at** | **datetime** |  | 
**signals** | [**List[AmICitedCitedPageSignalChange]**](AmICitedCitedPageSignalChange.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_cited_page_change import AmICitedCitedPageChange

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCitedPageChange from a JSON string
am_i_cited_cited_page_change_instance = AmICitedCitedPageChange.from_json(json)
# print the JSON string representation of the object
print(AmICitedCitedPageChange.to_json())

# convert the object into a dict
am_i_cited_cited_page_change_dict = am_i_cited_cited_page_change_instance.to_dict()
# create an instance of AmICitedCitedPageChange from a dict
am_i_cited_cited_page_change_from_dict = AmICitedCitedPageChange.from_dict(am_i_cited_cited_page_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


