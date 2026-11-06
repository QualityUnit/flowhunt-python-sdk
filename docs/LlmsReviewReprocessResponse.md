# LlmsReviewReprocessResponse

Result of a manual competitor re-process request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled** | **int** |  | 

## Example

```python
from flowhunt.models.llms_review_reprocess_response import LlmsReviewReprocessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LlmsReviewReprocessResponse from a JSON string
llms_review_reprocess_response_instance = LlmsReviewReprocessResponse.from_json(json)
# print the JSON string representation of the object
print(LlmsReviewReprocessResponse.to_json())

# convert the object into a dict
llms_review_reprocess_response_dict = llms_review_reprocess_response_instance.to_dict()
# create an instance of LlmsReviewReprocessResponse from a dict
llms_review_reprocess_response_from_dict = LlmsReviewReprocessResponse.from_dict(llms_review_reprocess_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


