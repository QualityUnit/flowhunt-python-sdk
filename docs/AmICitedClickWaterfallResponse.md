# AmICitedClickWaterfallResponse

The click change between two periods, decomposed and reconciled.  ``delta_clicks`` equals the sum of every bucket's ``delta_clicks``, always: the residual Search Console's anonymisation leaves behind — and, at the query altitude, the paid clicks whose search term the ad network withheld — is carried by the ``unattributed`` bucket rather than absorbed into the other four.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**altitude** | [**WaterfallAltitude**](WaterfallAltitude.md) |  | 
**current_period** | [**AmICitedWaterfallPeriodResponse**](AmICitedWaterfallPeriodResponse.md) |  | 
**prior_period** | [**AmICitedWaterfallPeriodResponse**](AmICitedWaterfallPeriodResponse.md) |  | 
**delta_clicks** | **int** |  | 
**buckets** | [**List[AmICitedWaterfallBucketResponse]**](AmICitedWaterfallBucketResponse.md) |  | 
**unchanged_dimensions** | **int** |  | 
**impression_only_arrivals** | **int** |  | [optional] [default to 0]
**warnings** | [**List[WaterfallWarning]**](WaterfallWarning.md) |  | [optional] 
**organic_platforms** | **List[str]** |  | [optional] 
**paid_platforms** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_click_waterfall_response import AmICitedClickWaterfallResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedClickWaterfallResponse from a JSON string
am_i_cited_click_waterfall_response_instance = AmICitedClickWaterfallResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedClickWaterfallResponse.to_json())

# convert the object into a dict
am_i_cited_click_waterfall_response_dict = am_i_cited_click_waterfall_response_instance.to_dict()
# create an instance of AmICitedClickWaterfallResponse from a dict
am_i_cited_click_waterfall_response_from_dict = AmICitedClickWaterfallResponse.from_dict(am_i_cited_click_waterfall_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


