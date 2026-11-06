# AmICitedBrandOverrideListResponse

A domain's brand merges and hides, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**overrides** | [**List[AmICitedBrandOverrideResponse]**](AmICitedBrandOverrideResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_brand_override_list_response import AmICitedBrandOverrideListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedBrandOverrideListResponse from a JSON string
am_i_cited_brand_override_list_response_instance = AmICitedBrandOverrideListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedBrandOverrideListResponse.to_json())

# convert the object into a dict
am_i_cited_brand_override_list_response_dict = am_i_cited_brand_override_list_response_instance.to_dict()
# create an instance of AmICitedBrandOverrideListResponse from a dict
am_i_cited_brand_override_list_response_from_dict = AmICitedBrandOverrideListResponse.from_dict(am_i_cited_brand_override_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


