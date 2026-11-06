# GooglePPCKeywordResponse

One grouped paid keyword.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cost_micros** | **int** |  | 
**currency_code** | **str** |  | 
**conversions** | **float** |  | 
**conversions_value** | **float** |  | [optional] [default to 0]
**average_cpc_micros** | **int** |  | 
**impression_share** | **float** |  | [optional] [default to 0]
**keyword_norm** | **str** |  | 
**keyword_raw** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**ad_group_id** | **str** |  | 
**ad_group_name** | **str** |  | 
**match_type** | **str** |  | 
**status** | **str** |  | 
**quality_score** | **int** |  | 
**search_term_count** | **int** |  | 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.google_ppc_keyword_response import GooglePPCKeywordResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCKeywordResponse from a JSON string
google_ppc_keyword_response_instance = GooglePPCKeywordResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCKeywordResponse.to_json())

# convert the object into a dict
google_ppc_keyword_response_dict = google_ppc_keyword_response_instance.to_dict()
# create an instance of GooglePPCKeywordResponse from a dict
google_ppc_keyword_response_from_dict = GooglePPCKeywordResponse.from_dict(google_ppc_keyword_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


