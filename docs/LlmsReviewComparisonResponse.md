# LlmsReviewComparisonResponse

The domain + its competitors, compared by llms.txt score.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | [**List[LlmsReviewComparisonRow]**](LlmsReviewComparisonRow.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.llms_review_comparison_response import LlmsReviewComparisonResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LlmsReviewComparisonResponse from a JSON string
llms_review_comparison_response_instance = LlmsReviewComparisonResponse.from_json(json)
# print the JSON string representation of the object
print(LlmsReviewComparisonResponse.to_json())

# convert the object into a dict
llms_review_comparison_response_dict = llms_review_comparison_response_instance.to_dict()
# create an instance of LlmsReviewComparisonResponse from a dict
llms_review_comparison_response_from_dict = LlmsReviewComparisonResponse.from_dict(llms_review_comparison_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


