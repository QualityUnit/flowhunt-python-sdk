# PerDayFeedback

Per-day feedback event breakdown for the sessions chart.  Each signal segment sums the day's deduplicated per-message counts into an event total — a message toggled down→up→down contributes once, in its final state — so several signals on one session each add to their own segment. ``session_count`` is the day's session total and is rendered as its own chart segment. ``escalated`` counts sessions rather than events — a session that reached a human is one escalation however many assist steps ran.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | Date in YYYY-MM-DD format | 
**positive** | **int** | Count of positive feedback events | [optional] [default to 0]
**negative** | **int** | Count of negative feedback events | [optional] [default to 0]
**error** | **int** | Count of error messages | [optional] [default to 0]
**session_count** | **int** | Total sessions created that day | [optional] [default to 0]
**escalated** | **int** | Count of sessions escalated to a human | [optional] [default to 0]

## Example

```python
from flowhunt.models.per_day_feedback import PerDayFeedback

# TODO update the JSON string below
json = "{}"
# create an instance of PerDayFeedback from a JSON string
per_day_feedback_instance = PerDayFeedback.from_json(json)
# print the JSON string representation of the object
print(PerDayFeedback.to_json())

# convert the object into a dict
per_day_feedback_dict = per_day_feedback_instance.to_dict()
# create an instance of PerDayFeedback from a dict
per_day_feedback_from_dict = PerDayFeedback.from_dict(per_day_feedback_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


