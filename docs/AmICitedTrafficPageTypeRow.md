# AmICitedTrafficPageTypeRow

What one source sent to one kind of page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**page_type** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_traffic_page_type_row import AmICitedTrafficPageTypeRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTrafficPageTypeRow from a JSON string
am_i_cited_traffic_page_type_row_instance = AmICitedTrafficPageTypeRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedTrafficPageTypeRow.to_json())

# convert the object into a dict
am_i_cited_traffic_page_type_row_dict = am_i_cited_traffic_page_type_row_instance.to_dict()
# create an instance of AmICitedTrafficPageTypeRow from a dict
am_i_cited_traffic_page_type_row_from_dict = AmICitedTrafficPageTypeRow.from_dict(am_i_cited_traffic_page_type_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


