# CmsTaxonomyTermResponse

One term of a taxonomy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**slug** | **str** |  | 
**count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.cms_taxonomy_term_response import CmsTaxonomyTermResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CmsTaxonomyTermResponse from a JSON string
cms_taxonomy_term_response_instance = CmsTaxonomyTermResponse.from_json(json)
# print the JSON string representation of the object
print(CmsTaxonomyTermResponse.to_json())

# convert the object into a dict
cms_taxonomy_term_response_dict = cms_taxonomy_term_response_instance.to_dict()
# create an instance of CmsTaxonomyTermResponse from a dict
cms_taxonomy_term_response_from_dict = CmsTaxonomyTermResponse.from_dict(cms_taxonomy_term_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


