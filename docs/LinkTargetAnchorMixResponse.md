# LinkTargetAnchorMixResponse

A priority page's anchor profile and the next anchor to ask for (#11253).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **str** |  | 
**url** | **str** |  | 
**live_links** | **int** |  | 
**counts** | **Dict[str, int]** |  | 
**anchors** | [**List[AnchorUseSchema]**](AnchorUseSchema.md) |  | 
**over_optimized** | **bool** | More than 30% exact-match anchors on five or more live links | 
**recommended_type** | [**AnchorType**](AnchorType.md) |  | [optional] 
**recommended_text** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_target_anchor_mix_response import LinkTargetAnchorMixResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetAnchorMixResponse from a JSON string
link_target_anchor_mix_response_instance = LinkTargetAnchorMixResponse.from_json(json)
# print the JSON string representation of the object
print(LinkTargetAnchorMixResponse.to_json())

# convert the object into a dict
link_target_anchor_mix_response_dict = link_target_anchor_mix_response_instance.to_dict()
# create an instance of LinkTargetAnchorMixResponse from a dict
link_target_anchor_mix_response_from_dict = LinkTargetAnchorMixResponse.from_dict(link_target_anchor_mix_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


