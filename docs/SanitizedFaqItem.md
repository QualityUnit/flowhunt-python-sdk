# SanitizedFaqItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**question** | **str** | Question of an imported FAQ that had HTML/links removed | 
**fields** | **List[str]** | Fields from which HTML/links were stripped before import | 

## Example

```python
from flowhunt.models.sanitized_faq_item import SanitizedFaqItem

# TODO update the JSON string below
json = "{}"
# create an instance of SanitizedFaqItem from a JSON string
sanitized_faq_item_instance = SanitizedFaqItem.from_json(json)
# print the JSON string representation of the object
print(SanitizedFaqItem.to_json())

# convert the object into a dict
sanitized_faq_item_dict = sanitized_faq_item_instance.to_dict()
# create an instance of SanitizedFaqItem from a dict
sanitized_faq_item_from_dict = SanitizedFaqItem.from_dict(sanitized_faq_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


