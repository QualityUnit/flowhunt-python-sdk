# AmICitedGA4CleansingPredicateRequest

One comparison against a category-allowlisted raw GA4 field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** |  | 
**operator** | [**SegmentRuleOperator**](SegmentRuleOperator.md) |  | 
**value** | [**Value2**](Value2.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_predicate_request import AmICitedGA4CleansingPredicateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingPredicateRequest from a JSON string
am_i_cited_ga4_cleansing_predicate_request_instance = AmICitedGA4CleansingPredicateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingPredicateRequest.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_predicate_request_dict = am_i_cited_ga4_cleansing_predicate_request_instance.to_dict()
# create an instance of AmICitedGA4CleansingPredicateRequest from a dict
am_i_cited_ga4_cleansing_predicate_request_from_dict = AmICitedGA4CleansingPredicateRequest.from_dict(am_i_cited_ga4_cleansing_predicate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


