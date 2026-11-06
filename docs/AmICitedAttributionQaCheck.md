# AmICitedAttributionQaCheck

One attribution check with evidence and a failure action.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**status** | **str** |  | 
**detail** | **str** |  | 
**remediation** | **str** |  | 
**observed** | [**Dict[str, ObservedValue]**](ObservedValue.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_attribution_qa_check import AmICitedAttributionQaCheck

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAttributionQaCheck from a JSON string
am_i_cited_attribution_qa_check_instance = AmICitedAttributionQaCheck.from_json(json)
# print the JSON string representation of the object
print(AmICitedAttributionQaCheck.to_json())

# convert the object into a dict
am_i_cited_attribution_qa_check_dict = am_i_cited_attribution_qa_check_instance.to_dict()
# create an instance of AmICitedAttributionQaCheck from a dict
am_i_cited_attribution_qa_check_from_dict = AmICitedAttributionQaCheck.from_dict(am_i_cited_attribution_qa_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


