# IntentHourItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour** | **int** |  | 
**intent** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.intent_hour_item import IntentHourItem

# TODO update the JSON string below
json = "{}"
# create an instance of IntentHourItem from a JSON string
intent_hour_item_instance = IntentHourItem.from_json(json)
# print the JSON string representation of the object
print(IntentHourItem.to_json())

# convert the object into a dict
intent_hour_item_dict = intent_hour_item_instance.to_dict()
# create an instance of IntentHourItem from a dict
intent_hour_item_from_dict = IntentHourItem.from_dict(intent_hour_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


