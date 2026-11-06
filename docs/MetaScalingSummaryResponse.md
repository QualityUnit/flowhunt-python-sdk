# MetaScalingSummaryResponse

The scaling verdict, with both sides of the comparison it rests on.  `verdict` is `unavailable` rather than `hold` when either marginal CAC or mature contribution is missing: \"we cannot tell\" and \"do not scale\" are different answers and only one of them is a recommendation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_spend_tier** | **str** |  | 
**marginal_cac_micros** | **float** |  | 
**mature_contribution_ltv_micros** | **float** |  | 
**headroom_micros** | **float** |  | 
**verdict** | **str** |  | 
**unavailable_reason** | **str** |  | 
**observation_count** | **int** |  | 

## Example

```python
from flowhunt.models.meta_scaling_summary_response import MetaScalingSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingSummaryResponse from a JSON string
meta_scaling_summary_response_instance = MetaScalingSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingSummaryResponse.to_json())

# convert the object into a dict
meta_scaling_summary_response_dict = meta_scaling_summary_response_instance.to_dict()
# create an instance of MetaScalingSummaryResponse from a dict
meta_scaling_summary_response_from_dict = MetaScalingSummaryResponse.from_dict(meta_scaling_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


