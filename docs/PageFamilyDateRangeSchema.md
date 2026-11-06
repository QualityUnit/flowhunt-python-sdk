# PageFamilyDateRangeSchema

An inclusive report window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.page_family_date_range_schema import PageFamilyDateRangeSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PageFamilyDateRangeSchema from a JSON string
page_family_date_range_schema_instance = PageFamilyDateRangeSchema.from_json(json)
# print the JSON string representation of the object
print(PageFamilyDateRangeSchema.to_json())

# convert the object into a dict
page_family_date_range_schema_dict = page_family_date_range_schema_instance.to_dict()
# create an instance of PageFamilyDateRangeSchema from a dict
page_family_date_range_schema_from_dict = PageFamilyDateRangeSchema.from_dict(page_family_date_range_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


