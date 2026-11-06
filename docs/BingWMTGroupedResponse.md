# BingWMTGroupedResponse

A server-filtered and sorted page of grouped Bing metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] 
**items** | [**List[BingWMTGroupedRowResponse]**](BingWMTGroupedRowResponse.md) |  | 
**total** | **int** |  | 
**offset** | **int** |  | 
**limit** | **int** |  | 

## Example

```python
from flowhunt.models.bing_wmt_grouped_response import BingWMTGroupedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTGroupedResponse from a JSON string
bing_wmt_grouped_response_instance = BingWMTGroupedResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTGroupedResponse.to_json())

# convert the object into a dict
bing_wmt_grouped_response_dict = bing_wmt_grouped_response_instance.to_dict()
# create an instance of BingWMTGroupedResponse from a dict
bing_wmt_grouped_response_from_dict = BingWMTGroupedResponse.from_dict(bing_wmt_grouped_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


