# AnchorSearchSummary

Population statistics for one scope and anchor match mode.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** |  | 
**match_mode** | **str** |  | 
**population** | **int** |  | 
**measured_population** | **int** |  | 
**zero_link_rows** | **int** |  | 
**correlations** | [**AnchorSearchCorrelations**](AnchorSearchCorrelations.md) |  | 
**referring_page_correlations** | [**AnchorSearchCorrelations**](AnchorSearchCorrelations.md) |  | [optional] 
**bins** | [**List[AnchorSearchBin]**](AnchorSearchBin.md) |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_summary import AnchorSearchSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchSummary from a JSON string
anchor_search_summary_instance = AnchorSearchSummary.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchSummary.to_json())

# convert the object into a dict
anchor_search_summary_dict = anchor_search_summary_instance.to_dict()
# create an instance of AnchorSearchSummary from a dict
anchor_search_summary_from_dict = AnchorSearchSummary.from_dict(anchor_search_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


