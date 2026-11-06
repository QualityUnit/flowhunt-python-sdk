# AmICitedMarketingChannelDayResponse

One imported day of one detail of a channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**sub_label** | **str** |  | 
**spend_micros** | **int** |  | 
**clicks** | **int** |  | [optional] 
**impressions** | **int** |  | [optional] 
**reach** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_marketing_channel_day_response import AmICitedMarketingChannelDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarketingChannelDayResponse from a JSON string
am_i_cited_marketing_channel_day_response_instance = AmICitedMarketingChannelDayResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarketingChannelDayResponse.to_json())

# convert the object into a dict
am_i_cited_marketing_channel_day_response_dict = am_i_cited_marketing_channel_day_response_instance.to_dict()
# create an instance of AmICitedMarketingChannelDayResponse from a dict
am_i_cited_marketing_channel_day_response_from_dict = AmICitedMarketingChannelDayResponse.from_dict(am_i_cited_marketing_channel_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


