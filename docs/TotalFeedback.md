# TotalFeedback


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**positive** | **int** | Total positive feedback events | [optional] [default to 0]
**negative** | **int** | Total negative feedback events | [optional] [default to 0]
**error** | **int** | Total error messages | [optional] [default to 0]
**session_count** | **int** | Total sessions created in the range | [optional] [default to 0]
**avg_messages_per_session** | **float** | Average end-user messages per session in the range | [optional] [default to 0.0]
**avg_cost_per_session** | **float** | Average credits spent per session in the range | [optional] [default to 0.0]
**escalated** | **int** | Total sessions escalated to a human | [optional] [default to 0]

## Example

```python
from flowhunt.models.total_feedback import TotalFeedback

# TODO update the JSON string below
json = "{}"
# create an instance of TotalFeedback from a JSON string
total_feedback_instance = TotalFeedback.from_json(json)
# print the JSON string representation of the object
print(TotalFeedback.to_json())

# convert the object into a dict
total_feedback_dict = total_feedback_instance.to_dict()
# create an instance of TotalFeedback from a dict
total_feedback_from_dict = TotalFeedback.from_dict(total_feedback_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


