# AmICitedLocalResultOutcomeItem

What happened to one submitted result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** | Position of the result in the request. | 
**outcome** | **str** | &#x60;created&#x60; stored a new answer, &#x60;updated&#x60; replaced that day&#39;s answer, &#x60;unchanged&#x60; matched what is already stored, &#x60;rejected&#x60; was not stored (see &#x60;error_code&#x60;). | 
**prompt_id** | **str** | The tracked prompt the result was filed under. | [optional] 
**prompt_created** | **bool** | The prompt did not exist and was created for this result. | [optional] [default to False]
**response_id** | **str** | Id of the stored answer; stable for the same day. | [optional] 
**error_code** | **str** | Why a result was rejected. &#x60;conflict&#x60; is safe to send again; &#x60;too_old&#x60; is more than 14 days old and must be dropped; &#x60;prompt_limit_reached&#x60; needs a higher plan or fewer prompts; &#x60;daily_limit_reached&#x60; means the free daily prompt limit is used up, so try again tomorrow; &#x60;pass_day_mismatch&#x60; means the result was not checked on the pass day, so send it with that day&#39;s pass. | [optional] 
**error** | **str** | Human-readable rejection reason. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_local_result_outcome_item import AmICitedLocalResultOutcomeItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLocalResultOutcomeItem from a JSON string
am_i_cited_local_result_outcome_item_instance = AmICitedLocalResultOutcomeItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedLocalResultOutcomeItem.to_json())

# convert the object into a dict
am_i_cited_local_result_outcome_item_dict = am_i_cited_local_result_outcome_item_instance.to_dict()
# create an instance of AmICitedLocalResultOutcomeItem from a dict
am_i_cited_local_result_outcome_item_from_dict = AmICitedLocalResultOutcomeItem.from_dict(am_i_cited_local_result_outcome_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


