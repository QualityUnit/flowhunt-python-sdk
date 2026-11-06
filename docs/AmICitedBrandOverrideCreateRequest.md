# AmICitedBrandOverrideCreateRequest

Merge a brand into another, or never suggest it as a competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**brand_name** | **str** | The brand as shown. | 
**action** | [**BrandOverrideAction**](BrandOverrideAction.md) | merge: count this brand under target_name. hide: never suggest it as a detected competitor. | 
**target_name** | **str** | The brand to merge into; required for merge. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_brand_override_create_request import AmICitedBrandOverrideCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedBrandOverrideCreateRequest from a JSON string
am_i_cited_brand_override_create_request_instance = AmICitedBrandOverrideCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedBrandOverrideCreateRequest.to_json())

# convert the object into a dict
am_i_cited_brand_override_create_request_dict = am_i_cited_brand_override_create_request_instance.to_dict()
# create an instance of AmICitedBrandOverrideCreateRequest from a dict
am_i_cited_brand_override_create_request_from_dict = AmICitedBrandOverrideCreateRequest.from_dict(am_i_cited_brand_override_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


