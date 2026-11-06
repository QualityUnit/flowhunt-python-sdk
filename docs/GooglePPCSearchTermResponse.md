# GooglePPCSearchTermResponse

One grouped paid search term.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search_term_norm** | **str** |  | 
**search_term_raw** | **str** |  | 
**matched_keyword_norm** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**ad_group_id** | **str** |  | 
**ad_group_name** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cost_micros** | **int** |  | 
**conversions** | **float** |  | 
**currency_code** | **str** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.google_ppc_search_term_response import GooglePPCSearchTermResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCSearchTermResponse from a JSON string
google_ppc_search_term_response_instance = GooglePPCSearchTermResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCSearchTermResponse.to_json())

# convert the object into a dict
google_ppc_search_term_response_dict = google_ppc_search_term_response_instance.to_dict()
# create an instance of GooglePPCSearchTermResponse from a dict
google_ppc_search_term_response_from_dict = GooglePPCSearchTermResponse.from_dict(google_ppc_search_term_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


