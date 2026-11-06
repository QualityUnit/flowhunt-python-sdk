# LinkSuggestionBulkFilter

Every suggestion a mass action targets when no explicit ids are given.  Carries the same stacked `filter` conditions `GET /suggestions` accepts (`LINK_SUGGESTION_FILTER_FIELDS`), and its `rule_id` drill-down scope, so a mass toggle by filter can never disagree with the suggestions table about what \"filtered\" meant. Mirrors `LinkRuleBulkFilter`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | **List[str]** | Up to 20 &#x60;field:operator:value&#x60; conditions, e.g. &#x60;page:contains:/blog/&#x60;. Different fields AND, and so do repeats of one field, except &#x60;is&#x60;, which ORs: repeat &#x60;page:is:&lt;url&gt;&#x60; to read a list of URLs. A field&#39;s repeated &#x60;is&#x60; values count as one condition, up to 500 values in all. &#x60;gte&#x60;/&#x60;lte&#x60; take a number, or a YYYY-MM-DD date on a date field. Fields on this report: anchor_text (contains, is, is_not, not_contains); applied_at (gte, is, is_not, lte); destination_url (contains, is, is_not, not_contains); keyword (contains, is, is_not, not_contains); occurrences (gte, lte); source_url (contains, is, is_not, not_contains); status (is, is_not). | [optional] 
**rule_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_suggestion_bulk_filter import LinkSuggestionBulkFilter

# TODO update the JSON string below
json = "{}"
# create an instance of LinkSuggestionBulkFilter from a JSON string
link_suggestion_bulk_filter_instance = LinkSuggestionBulkFilter.from_json(json)
# print the JSON string representation of the object
print(LinkSuggestionBulkFilter.to_json())

# convert the object into a dict
link_suggestion_bulk_filter_dict = link_suggestion_bulk_filter_instance.to_dict()
# create an instance of LinkSuggestionBulkFilter from a dict
link_suggestion_bulk_filter_from_dict = LinkSuggestionBulkFilter.from_dict(link_suggestion_bulk_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


