# AmICitedInstagramReportResponse

The window, the one before it, its days, and how complete it is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **str** |  | [optional] 
**username** | **str** |  | [optional] 
**followers_count** | **int** | Followers at the window&#39;s last read | [optional] 
**current** | [**InstagramPeriodResponse**](InstagramPeriodResponse.md) |  | 
**previous** | [**InstagramPeriodResponse**](InstagramPeriodResponse.md) |  | 
**days** | [**List[InstagramDayResponse]**](InstagramDayResponse.md) |  | 
**stored_days** | **int** |  | 
**window_days** | **int** |  | 
**sync_state** | **str** |  | [optional] 
**last_error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_instagram_report_response import AmICitedInstagramReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInstagramReportResponse from a JSON string
am_i_cited_instagram_report_response_instance = AmICitedInstagramReportResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInstagramReportResponse.to_json())

# convert the object into a dict
am_i_cited_instagram_report_response_dict = am_i_cited_instagram_report_response_instance.to_dict()
# create an instance of AmICitedInstagramReportResponse from a dict
am_i_cited_instagram_report_response_from_dict = AmICitedInstagramReportResponse.from_dict(am_i_cited_instagram_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


