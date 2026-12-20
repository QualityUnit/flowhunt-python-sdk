# IntentTotal


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**intent** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**peak_hour** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.intent_total import IntentTotal

# TODO update the JSON string below
json = "{}"
# create an instance of IntentTotal from a JSON string
intent_total_instance = IntentTotal.from_json(json)
# print the JSON string representation of the object
print(IntentTotal.to_json())

# convert the object into a dict
intent_total_dict = intent_total_instance.to_dict()
# create an instance of IntentTotal from a dict
intent_total_from_dict = IntentTotal.from_dict(intent_total_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


