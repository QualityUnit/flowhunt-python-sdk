# BrandInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**points** | [**List[BrandPoint]**](BrandPoint.md) |  | 
**pulses** | [**List[BrandPulse]**](BrandPulse.md) |  | 

## Example

```python
from flowhunt.models.brand_insight import BrandInsight

# TODO update the JSON string below
json = "{}"
# create an instance of BrandInsight from a JSON string
brand_insight_instance = BrandInsight.from_json(json)
# print the JSON string representation of the object
print(BrandInsight.to_json())

# convert the object into a dict
brand_insight_dict = brand_insight_instance.to_dict()
# create an instance of BrandInsight from a dict
brand_insight_from_dict = BrandInsight.from_dict(brand_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


