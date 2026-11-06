# BrandCompetitorSchema

A competitor named in one provider's answer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**url** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.brand_competitor_schema import BrandCompetitorSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BrandCompetitorSchema from a JSON string
brand_competitor_schema_instance = BrandCompetitorSchema.from_json(json)
# print the JSON string representation of the object
print(BrandCompetitorSchema.to_json())

# convert the object into a dict
brand_competitor_schema_dict = brand_competitor_schema_instance.to_dict()
# create an instance of BrandCompetitorSchema from a dict
brand_competitor_schema_from_dict = BrandCompetitorSchema.from_dict(brand_competitor_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


