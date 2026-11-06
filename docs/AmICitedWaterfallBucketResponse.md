# AmICitedWaterfallBucketResponse

One bucket's totals, and the dimensions that moved it most.  ``dimensions`` counts every dimension in the bucket; ``contributors`` lists only the largest movers. The ``unattributed`` bucket always has an empty list — its clicks belong to rows the platform declined to name.  ``channels`` splits the same totals between the engines that served them — one entry per platform with clicks in either window, omitted entirely for a platform with none in both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | [**WaterfallBucket**](WaterfallBucket.md) |  | 
**dimensions** | **int** |  | 
**current_clicks** | **int** |  | 
**prior_clicks** | **int** |  | 
**delta_clicks** | **int** |  | 
**contributors** | [**List[AmICitedWaterfallContributorResponse]**](AmICitedWaterfallContributorResponse.md) |  | [optional] 
**contributor_count** | **int** |  | [optional] [default to 0]
**channels** | [**List[AmICitedWaterfallChannelResponse]**](AmICitedWaterfallChannelResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_waterfall_bucket_response import AmICitedWaterfallBucketResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWaterfallBucketResponse from a JSON string
am_i_cited_waterfall_bucket_response_instance = AmICitedWaterfallBucketResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWaterfallBucketResponse.to_json())

# convert the object into a dict
am_i_cited_waterfall_bucket_response_dict = am_i_cited_waterfall_bucket_response_instance.to_dict()
# create an instance of AmICitedWaterfallBucketResponse from a dict
am_i_cited_waterfall_bucket_response_from_dict = AmICitedWaterfallBucketResponse.from_dict(am_i_cited_waterfall_bucket_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


