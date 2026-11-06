# AmICitedGa4MatchRule

One UTM condition a GA4 visit must meet to count for the channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** | The GA4 session dimension: utm_source, utm_medium or utm_campaign | 
**operator** | **str** |  | 
**value** | **str** | Compared without case, e.g. heureka | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_match_rule import AmICitedGa4MatchRule

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGa4MatchRule from a JSON string
am_i_cited_ga4_match_rule_instance = AmICitedGa4MatchRule.from_json(json)
# print the JSON string representation of the object
print(AmICitedGa4MatchRule.to_json())

# convert the object into a dict
am_i_cited_ga4_match_rule_dict = am_i_cited_ga4_match_rule_instance.to_dict()
# create an instance of AmICitedGa4MatchRule from a dict
am_i_cited_ga4_match_rule_from_dict = AmICitedGa4MatchRule.from_dict(am_i_cited_ga4_match_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


