# AmICitedWaterfallChannelResponse

One platform's share of a bucket that was decided site-wide.  ``platform`` is the warehouse's own token (``gsc``, ``bing_wmt``, and at the query altitude ``google_ads`` and ``bing_ads`` too), so the client owns the display copy. The bucket is not re-decided per platform, which is why ``delta_clicks`` may oppose the bucket's own sign — a query that grew overall can have declined on one engine. It is reported signed, and the entries still sum exactly to the bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**current_clicks** | **int** |  | 
**prior_clicks** | **int** |  | 
**delta_clicks** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_waterfall_channel_response import AmICitedWaterfallChannelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWaterfallChannelResponse from a JSON string
am_i_cited_waterfall_channel_response_instance = AmICitedWaterfallChannelResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWaterfallChannelResponse.to_json())

# convert the object into a dict
am_i_cited_waterfall_channel_response_dict = am_i_cited_waterfall_channel_response_instance.to_dict()
# create an instance of AmICitedWaterfallChannelResponse from a dict
am_i_cited_waterfall_channel_response_from_dict = AmICitedWaterfallChannelResponse.from_dict(am_i_cited_waterfall_channel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


