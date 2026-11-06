# AmICitedResponseAd

A sponsored placement an engine returned alongside its answer.  Mirrors DataForSEO's ``chat_gpt_ad`` element (issue #7202). Kept apart from the cited sources: a paid placement is not a citation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**snippet** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**advertiser_name** | **str** |  | [optional] 
**advertiser_url** | **str** |  | [optional] 
**advertiser_favicon_url** | **str** |  | [optional] 
**rank_group** | **int** |  | [optional] 
**rank_absolute** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_response_ad import AmICitedResponseAd

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedResponseAd from a JSON string
am_i_cited_response_ad_instance = AmICitedResponseAd.from_json(json)
# print the JSON string representation of the object
print(AmICitedResponseAd.to_json())

# convert the object into a dict
am_i_cited_response_ad_dict = am_i_cited_response_ad_instance.to_dict()
# create an instance of AmICitedResponseAd from a dict
am_i_cited_response_ad_from_dict = AmICitedResponseAd.from_dict(am_i_cited_response_ad_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


