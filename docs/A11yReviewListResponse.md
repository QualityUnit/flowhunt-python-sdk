# A11yReviewListResponse

Every stored a11y review for a domain's host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reports** | [**List[A11yReviewReportResponse]**](A11yReviewReportResponse.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.a11y_review_list_response import A11yReviewListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of A11yReviewListResponse from a JSON string
a11y_review_list_response_instance = A11yReviewListResponse.from_json(json)
# print the JSON string representation of the object
print(A11yReviewListResponse.to_json())

# convert the object into a dict
a11y_review_list_response_dict = a11y_review_list_response_instance.to_dict()
# create an instance of A11yReviewListResponse from a dict
a11y_review_list_response_from_dict = A11yReviewListResponse.from_dict(a11y_review_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


