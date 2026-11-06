# ChatGPTAdsProductFilter

One catalogue condition inside a product set.  Three rules the API documents and this rejects locally instead of spending a request on: the field and operator both come from fixed lists, the ordering operators apply only to the two numeric fields, and comparison values travel as strings even when they are numbers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** | Catalogue attribute to match on. | 
**operator** | **str** | in for membership; gt/gte/lt/lte for price and star_rating only. | 
**values** | **List[str]** | Values to match. Numbers are sent as strings, e.g. [\&quot;4.5\&quot;]. An ordering operator takes exactly one. | 

## Example

```python
from flowhunt.models.chat_gpt_ads_product_filter import ChatGPTAdsProductFilter

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsProductFilter from a JSON string
chat_gpt_ads_product_filter_instance = ChatGPTAdsProductFilter.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsProductFilter.to_json())

# convert the object into a dict
chat_gpt_ads_product_filter_dict = chat_gpt_ads_product_filter_instance.to_dict()
# create an instance of ChatGPTAdsProductFilter from a dict
chat_gpt_ads_product_filter_from_dict = ChatGPTAdsProductFilter.from_dict(chat_gpt_ads_product_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


