# AmICitedChannelGa4Bucket

GA4 visits the channel's rules select over one month or the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | &#x60;&#x60;YYYY-MM&#x60;&#x60;, or &#x60;&#x60;total&#x60;&#x60; | 
**visits** | **int** |  | 
**conversions** | **float** | Last-touch attributed conversions | 
**revenue_micros** | **int** | Attributed value in the reporting currency; null when none was measured or a day&#39;s currency could not be converted | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_channel_ga4_bucket import AmICitedChannelGa4Bucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedChannelGa4Bucket from a JSON string
am_i_cited_channel_ga4_bucket_instance = AmICitedChannelGa4Bucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedChannelGa4Bucket.to_json())

# convert the object into a dict
am_i_cited_channel_ga4_bucket_dict = am_i_cited_channel_ga4_bucket_instance.to_dict()
# create an instance of AmICitedChannelGa4Bucket from a dict
am_i_cited_channel_ga4_bucket_from_dict = AmICitedChannelGa4Bucket.from_dict(am_i_cited_channel_ga4_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


