# PageFamilyTrafficSchema

One family: its head, its members, and the summed traffic of both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**family_id** | **str** |  | 
**head_url** | **str** |  | 
**head_traffic** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | 
**member_count** | **int** |  | 
**covered_members** | **int** |  | 
**covered_share** | **float** |  | [optional] 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 
**paid_clicks** | **int** |  | 
**visits** | **int** |  | 
**conversions** | **float** |  | 
**by_language** | [**List[PageFamilyLanguageTotalSchema]**](PageFamilyLanguageTotalSchema.md) |  | 
**members** | [**List[PageFamilyTrafficMemberSchema]**](PageFamilyTrafficMemberSchema.md) |  | 

## Example

```python
from flowhunt.models.page_family_traffic_schema import PageFamilyTrafficSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PageFamilyTrafficSchema from a JSON string
page_family_traffic_schema_instance = PageFamilyTrafficSchema.from_json(json)
# print the JSON string representation of the object
print(PageFamilyTrafficSchema.to_json())

# convert the object into a dict
page_family_traffic_schema_dict = page_family_traffic_schema_instance.to_dict()
# create an instance of PageFamilyTrafficSchema from a dict
page_family_traffic_schema_from_dict = PageFamilyTrafficSchema.from_dict(page_family_traffic_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


