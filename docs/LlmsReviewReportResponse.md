# LlmsReviewReportResponse

Full stored llms.txt review report for a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**llms_txt_url** | **str** |  | 
**http_status** | **int** |  | [optional] 
**fetch_error** | **str** |  | [optional] 
**raw_content** | **str** |  | [optional] 
**checks** | [**List[LlmsCheckResultSchema]**](LlmsCheckResultSchema.md) |  | [optional] [default to []]
**score** | **float** |  | 
**generated_at** | **str** |  | 

## Example

```python
from flowhunt.models.llms_review_report_response import LlmsReviewReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LlmsReviewReportResponse from a JSON string
llms_review_report_response_instance = LlmsReviewReportResponse.from_json(json)
# print the JSON string representation of the object
print(LlmsReviewReportResponse.to_json())

# convert the object into a dict
llms_review_report_response_dict = llms_review_report_response_instance.to_dict()
# create an instance of LlmsReviewReportResponse from a dict
llms_review_report_response_from_dict = LlmsReviewReportResponse.from_dict(llms_review_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


