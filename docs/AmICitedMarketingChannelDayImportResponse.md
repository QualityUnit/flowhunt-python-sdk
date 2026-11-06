# AmICitedMarketingChannelDayImportResponse

What a daily-rows import replaced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**imported** | **int** |  | 
**start** | **date** | First date the file covered; rows replaced | 
**end** | **date** | Last date the file covered, inclusive | 

## Example

```python
from flowhunt.models.am_i_cited_marketing_channel_day_import_response import AmICitedMarketingChannelDayImportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarketingChannelDayImportResponse from a JSON string
am_i_cited_marketing_channel_day_import_response_instance = AmICitedMarketingChannelDayImportResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarketingChannelDayImportResponse.to_json())

# convert the object into a dict
am_i_cited_marketing_channel_day_import_response_dict = am_i_cited_marketing_channel_day_import_response_instance.to_dict()
# create an instance of AmICitedMarketingChannelDayImportResponse from a dict
am_i_cited_marketing_channel_day_import_response_from_dict = AmICitedMarketingChannelDayImportResponse.from_dict(am_i_cited_marketing_channel_day_import_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


