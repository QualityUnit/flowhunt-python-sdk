# AmICitedAdPlatformCost

One connected advertising platform's spend for the selected window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**spend_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ad_platform_cost import AmICitedAdPlatformCost

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdPlatformCost from a JSON string
am_i_cited_ad_platform_cost_instance = AmICitedAdPlatformCost.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdPlatformCost.to_json())

# convert the object into a dict
am_i_cited_ad_platform_cost_dict = am_i_cited_ad_platform_cost_instance.to_dict()
# create an instance of AmICitedAdPlatformCost from a dict
am_i_cited_ad_platform_cost_from_dict = AmICitedAdPlatformCost.from_dict(am_i_cited_ad_platform_cost_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


