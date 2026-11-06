# AmICitedObservedAd

One sponsored placement as our scrapes observed it, and where.  The link back to the prompt is the point of this view, so ``prompt_id`` and ``prompt_content`` ride along. ``prompt_content`` is ``None`` when the prompt has since been deleted — the occurrence still happened, so the ad is kept and the UI simply drops the link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad** | [**AmICitedResponseAd**](AmICitedResponseAd.md) |  | 
**prompt_id** | **str** |  | [optional] 
**prompt_content** | **str** |  | [optional] 
**provider** | **str** |  | [optional] 
**seen_at** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_observed_ad import AmICitedObservedAd

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedObservedAd from a JSON string
am_i_cited_observed_ad_instance = AmICitedObservedAd.from_json(json)
# print the JSON string representation of the object
print(AmICitedObservedAd.to_json())

# convert the object into a dict
am_i_cited_observed_ad_dict = am_i_cited_observed_ad_instance.to_dict()
# create an instance of AmICitedObservedAd from a dict
am_i_cited_observed_ad_from_dict = AmICitedObservedAd.from_dict(am_i_cited_observed_ad_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


