# CmsTaxonomyTermsRequest

List the terms of one taxonomy of the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxonomy** | **str** | A taxonomy slug from &#x60;cms_list_post_types&#x60;, e.g. category. | 

## Example

```python
from flowhunt.models.cms_taxonomy_terms_request import CmsTaxonomyTermsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CmsTaxonomyTermsRequest from a JSON string
cms_taxonomy_terms_request_instance = CmsTaxonomyTermsRequest.from_json(json)
# print the JSON string representation of the object
print(CmsTaxonomyTermsRequest.to_json())

# convert the object into a dict
cms_taxonomy_terms_request_dict = cms_taxonomy_terms_request_instance.to_dict()
# create an instance of CmsTaxonomyTermsRequest from a dict
cms_taxonomy_terms_request_from_dict = CmsTaxonomyTermsRequest.from_dict(cms_taxonomy_terms_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


