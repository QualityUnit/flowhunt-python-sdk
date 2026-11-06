# AmICitedAttributionQa

Checks that gate use of the report's attribution figures.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checks** | [**List[AmICitedAttributionQaCheck]**](AmICitedAttributionQaCheck.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_attribution_qa import AmICitedAttributionQa

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAttributionQa from a JSON string
am_i_cited_attribution_qa_instance = AmICitedAttributionQa.from_json(json)
# print the JSON string representation of the object
print(AmICitedAttributionQa.to_json())

# convert the object into a dict
am_i_cited_attribution_qa_dict = am_i_cited_attribution_qa_instance.to_dict()
# create an instance of AmICitedAttributionQa from a dict
am_i_cited_attribution_qa_from_dict = AmICitedAttributionQa.from_dict(am_i_cited_attribution_qa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


