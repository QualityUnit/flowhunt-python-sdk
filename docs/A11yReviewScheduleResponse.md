# A11yReviewScheduleResponse

Result of scheduling an async a11y review.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled** | **bool** |  | 
**url** | **str** |  | 

## Example

```python
from flowhunt.models.a11y_review_schedule_response import A11yReviewScheduleResponse

# TODO update the JSON string below
json = "{}"
# create an instance of A11yReviewScheduleResponse from a JSON string
a11y_review_schedule_response_instance = A11yReviewScheduleResponse.from_json(json)
# print the JSON string representation of the object
print(A11yReviewScheduleResponse.to_json())

# convert the object into a dict
a11y_review_schedule_response_dict = a11y_review_schedule_response_instance.to_dict()
# create an instance of A11yReviewScheduleResponse from a dict
a11y_review_schedule_response_from_dict = A11yReviewScheduleResponse.from_dict(a11y_review_schedule_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


