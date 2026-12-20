# AnchorSearchRow

One bounded query-grain or site-query-grain analysis row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_key** | **str** |  | 
**query** | **str** |  | 
**destination_url** | **str** |  | 
**landing_pages** | **int** |  | 
**graph_quality** | **str** |  | 
**exact_link_occurrences** | **int** |  | 
**wordform_link_occurrences** | **int** |  | 
**exact_referring_pages** | **int** |  | 
**wordform_referring_pages** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**avg_position** | **float** |  | 
**anchor_examples** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_row import AnchorSearchRow

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchRow from a JSON string
anchor_search_row_instance = AnchorSearchRow.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchRow.to_json())

# convert the object into a dict
anchor_search_row_dict = anchor_search_row_instance.to_dict()
# create an instance of AnchorSearchRow from a dict
anchor_search_row_from_dict = AnchorSearchRow.from_dict(anchor_search_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


