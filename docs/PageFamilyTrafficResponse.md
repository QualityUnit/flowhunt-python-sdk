# PageFamilyTrafficResponse

One page of the workspace's families, headed by canonical or x-default.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**families** | [**List[PageFamilyTrafficSchema]**](PageFamilyTrafficSchema.md) |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | 
**comparison_date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [optional] 
**comparison_families** | [**List[PageFamilyTrafficSchema]**](PageFamilyTrafficSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.page_family_traffic_response import PageFamilyTrafficResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PageFamilyTrafficResponse from a JSON string
page_family_traffic_response_instance = PageFamilyTrafficResponse.from_json(json)
# print the JSON string representation of the object
print(PageFamilyTrafficResponse.to_json())

# convert the object into a dict
page_family_traffic_response_dict = page_family_traffic_response_instance.to_dict()
# create an instance of PageFamilyTrafficResponse from a dict
page_family_traffic_response_from_dict = PageFamilyTrafficResponse.from_dict(page_family_traffic_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


