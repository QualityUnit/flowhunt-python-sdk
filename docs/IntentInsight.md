# IntentInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**timezone** | **str** |  | 
**hours** | [**List[IntentHourItem]**](IntentHourItem.md) |  | 
**intents** | [**List[IntentTotal]**](IntentTotal.md) |  | 

## Example

```python
from flowhunt.models.intent_insight import IntentInsight

# TODO update the JSON string below
json = "{}"
# create an instance of IntentInsight from a JSON string
intent_insight_instance = IntentInsight.from_json(json)
# print the JSON string representation of the object
print(IntentInsight.to_json())

# convert the object into a dict
intent_insight_dict = intent_insight_instance.to_dict()
# create an instance of IntentInsight from a dict
intent_insight_from_dict = IntentInsight.from_dict(intent_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


