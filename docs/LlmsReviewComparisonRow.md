# LlmsReviewComparisonRow

One host's llms.txt + homepage a11y scores in the competitor comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**llms_txt_url** | **str** |  | 
**score** | **float** |  | [optional] 
**generated_at** | **str** |  | [optional] 
**a11y_score** | **float** |  | [optional] 
**a11y_generated_at** | **str** |  | [optional] 
**sitemap_urls_total** | **int** |  | [optional] 
**webmcp_detected** | **bool** |  | [optional] 
**webmcp_kind** | **str** |  | [optional] 
**webmcp_tool_count** | **int** |  | [optional] 
**commerce_acp_detected** | **bool** |  | [optional] 
**commerce_ucp_detected** | **bool** |  | [optional] 
**cc_reachable** | **str** |  | [optional] 
**cc_index_status** | **str** |  | [optional] 
**cc_capture_count** | **int** |  | [optional] 
**cc_history** | [**List[CommonCrawlFootprintPointSchema]**](CommonCrawlFootprintPointSchema.md) |  | [optional] [default to []]
**cc_latest** | [**CommonCrawlLatestSchema**](CommonCrawlLatestSchema.md) |  | [optional] 
**citation_count** | **int** |  | [optional] 
**is_you** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.llms_review_comparison_row import LlmsReviewComparisonRow

# TODO update the JSON string below
json = "{}"
# create an instance of LlmsReviewComparisonRow from a JSON string
llms_review_comparison_row_instance = LlmsReviewComparisonRow.from_json(json)
# print the JSON string representation of the object
print(LlmsReviewComparisonRow.to_json())

# convert the object into a dict
llms_review_comparison_row_dict = llms_review_comparison_row_instance.to_dict()
# create an instance of LlmsReviewComparisonRow from a dict
llms_review_comparison_row_from_dict = LlmsReviewComparisonRow.from_dict(llms_review_comparison_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


