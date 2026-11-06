# AmICitedAcquisitionQueryRowResponse

One organic query's share of the acquisition value of its pages.  A NULL `keyword` is the engine's unallocatable row: clicks it reported for the pages without naming the query behind them, and the value that share of the traffic carried. It is shown rather than folded into the named queries, and its `intent` stays NULL along with it (#8853): display only, from the shared query-intent store.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**engine** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**average_position** | **float** |  | 
**estimated_value_micros** | **int** |  | 
**estimated_value_per_click_micros** | **float** |  | 
**unpriced_value_currencies** | **List[str]** |  | 
**intent** | **str** |  | 
**intent_confidence** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_acquisition_query_row_response import AmICitedAcquisitionQueryRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAcquisitionQueryRowResponse from a JSON string
am_i_cited_acquisition_query_row_response_instance = AmICitedAcquisitionQueryRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAcquisitionQueryRowResponse.to_json())

# convert the object into a dict
am_i_cited_acquisition_query_row_response_dict = am_i_cited_acquisition_query_row_response_instance.to_dict()
# create an instance of AmICitedAcquisitionQueryRowResponse from a dict
am_i_cited_acquisition_query_row_response_from_dict = AmICitedAcquisitionQueryRowResponse.from_dict(am_i_cited_acquisition_query_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


