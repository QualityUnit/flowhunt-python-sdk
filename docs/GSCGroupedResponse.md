# GSCGroupedResponse

A server-filtered and sorted page of grouped GSC metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] 
**items** | [**List[GSCGroupedRowResponse]**](GSCGroupedRowResponse.md) |  | 
**total** | **int** |  | 
**offset** | **int** |  | 
**limit** | **int** |  | 

## Example

```python
from flowhunt.models.gsc_grouped_response import GSCGroupedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCGroupedResponse from a JSON string
gsc_grouped_response_instance = GSCGroupedResponse.from_json(json)
# print the JSON string representation of the object
print(GSCGroupedResponse.to_json())

# convert the object into a dict
gsc_grouped_response_dict = gsc_grouped_response_instance.to_dict()
# create an instance of GSCGroupedResponse from a dict
gsc_grouped_response_from_dict = GSCGroupedResponse.from_dict(gsc_grouped_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


