# AmICitedEshopMetricLibraryResponse

The executive tile deck and grouped metric library.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**executive_tiles** | [**List[AmICitedEshopMetricResponse]**](AmICitedEshopMetricResponse.md) |  | 
**groups** | [**List[AmICitedEshopMetricGroupResponse]**](AmICitedEshopMetricGroupResponse.md) |  | 
**currency_code** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_metric_library_response import AmICitedEshopMetricLibraryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMetricLibraryResponse from a JSON string
am_i_cited_eshop_metric_library_response_instance = AmICitedEshopMetricLibraryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMetricLibraryResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_metric_library_response_dict = am_i_cited_eshop_metric_library_response_instance.to_dict()
# create an instance of AmICitedEshopMetricLibraryResponse from a dict
am_i_cited_eshop_metric_library_response_from_dict = AmICitedEshopMetricLibraryResponse.from_dict(am_i_cited_eshop_metric_library_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


