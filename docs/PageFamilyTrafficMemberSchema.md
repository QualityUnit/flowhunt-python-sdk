# PageFamilyTrafficMemberSchema

One page inside a family, its market and what it earned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**url_key** | **str** |  | 
**host** | **str** |  | 
**is_head** | **bool** |  | 
**is_x_default** | **bool** |  | 
**language** | **str** |  | [optional] 
**region** | **str** |  | [optional] 
**has_traffic_source** | **bool** |  | 
**traffic** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | 

## Example

```python
from flowhunt.models.page_family_traffic_member_schema import PageFamilyTrafficMemberSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PageFamilyTrafficMemberSchema from a JSON string
page_family_traffic_member_schema_instance = PageFamilyTrafficMemberSchema.from_json(json)
# print the JSON string representation of the object
print(PageFamilyTrafficMemberSchema.to_json())

# convert the object into a dict
page_family_traffic_member_schema_dict = page_family_traffic_member_schema_instance.to_dict()
# create an instance of PageFamilyTrafficMemberSchema from a dict
page_family_traffic_member_schema_from_dict = PageFamilyTrafficMemberSchema.from_dict(page_family_traffic_member_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


