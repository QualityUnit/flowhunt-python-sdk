# BrandBookSkillResponse

The rendered skill text an agent reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**markdown** | **str** |  | 
**char_count** | **int** |  | 

## Example

```python
from flowhunt.models.brand_book_skill_response import BrandBookSkillResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSkillResponse from a JSON string
brand_book_skill_response_instance = BrandBookSkillResponse.from_json(json)
# print the JSON string representation of the object
print(BrandBookSkillResponse.to_json())

# convert the object into a dict
brand_book_skill_response_dict = brand_book_skill_response_instance.to_dict()
# create an instance of BrandBookSkillResponse from a dict
brand_book_skill_response_from_dict = BrandBookSkillResponse.from_dict(brand_book_skill_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


