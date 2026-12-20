# BrandPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **str** |  | 
**branded_clicks** | **float** |  | 
**branded_impressions** | **float** |  | 
**non_branded_clicks** | **float** |  | 
**non_branded_impressions** | **float** |  | 
**expected_branded_impressions** | **float** |  | [optional] 
**provisional** | **bool** |  | 

## Example

```python
from flowhunt.models.brand_point import BrandPoint

# TODO update the JSON string below
json = "{}"
# create an instance of BrandPoint from a JSON string
brand_point_instance = BrandPoint.from_json(json)
# print the JSON string representation of the object
print(BrandPoint.to_json())

# convert the object into a dict
brand_point_dict = brand_point_instance.to_dict()
# create an instance of BrandPoint from a dict
brand_point_from_dict = BrandPoint.from_dict(brand_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


