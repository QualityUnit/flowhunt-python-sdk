# LinkTargetCandidateSchema

A page that could become a priority page, with its traffic.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**clicks** | **int** | Organic search clicks | 
**impressions** | **int** | Organic search impressions | 
**average_position** | **float** |  | [optional] 
**paid_clicks** | **int** | Clicks from paid search ads | [optional] [default to 0]
**paid_cost_micros** | **int** | Ad spend in micros; null when spent in several currencies | [optional] 
**paid_currency** | **str** |  | [optional] 
**visits** | **int** | Analytics visits from every channel; null without data | [optional] 

## Example

```python
from flowhunt.models.link_target_candidate_schema import LinkTargetCandidateSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetCandidateSchema from a JSON string
link_target_candidate_schema_instance = LinkTargetCandidateSchema.from_json(json)
# print the JSON string representation of the object
print(LinkTargetCandidateSchema.to_json())

# convert the object into a dict
link_target_candidate_schema_dict = link_target_candidate_schema_instance.to_dict()
# create an instance of LinkTargetCandidateSchema from a dict
link_target_candidate_schema_from_dict = LinkTargetCandidateSchema.from_dict(link_target_candidate_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


