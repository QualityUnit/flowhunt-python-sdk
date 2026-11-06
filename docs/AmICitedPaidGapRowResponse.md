# AmICitedPaidGapRowResponse

One search term we pay for and have never had an organic impression on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **str** |  | 
**keyword_raw** | **str** |  | 
**country** | **str** |  | [optional] 
**device** | **str** |  | [optional] 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**cost_micros** | **int** |  | [optional] 
**average_cpc_micros** | **int** |  | [optional] 
**historic_cost_micros** | **int** |  | [optional] 
**previous_cost_micros** | **int** |  | [optional] 
**cost_change** | **float** |  | [optional] 
**conversions_value** | **float** |  | [optional] 
**first_seen** | **date** |  | 
**is_brand** | **bool** |  | [optional] [default to False]
**closest_page** | **str** |  | [optional] 
**closest_page_similarity** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_paid_gap_row_response import AmICitedPaidGapRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidGapRowResponse from a JSON string
am_i_cited_paid_gap_row_response_instance = AmICitedPaidGapRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidGapRowResponse.to_json())

# convert the object into a dict
am_i_cited_paid_gap_row_response_dict = am_i_cited_paid_gap_row_response_instance.to_dict()
# create an instance of AmICitedPaidGapRowResponse from a dict
am_i_cited_paid_gap_row_response_from_dict = AmICitedPaidGapRowResponse.from_dict(am_i_cited_paid_gap_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


