# MissingCostMarginPct

Margin assumed for a line with no purchase cost anywhere. A stated assumption, and every line it touches is labelled as one. Null means none is set, and such a line is reported as missing a cost. Required, so an omitted field cannot clear a stated margin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from flowhunt.models.missing_cost_margin_pct import MissingCostMarginPct

# TODO update the JSON string below
json = "{}"
# create an instance of MissingCostMarginPct from a JSON string
missing_cost_margin_pct_instance = MissingCostMarginPct.from_json(json)
# print the JSON string representation of the object
print(MissingCostMarginPct.to_json())

# convert the object into a dict
missing_cost_margin_pct_dict = missing_cost_margin_pct_instance.to_dict()
# create an instance of MissingCostMarginPct from a dict
missing_cost_margin_pct_from_dict = MissingCostMarginPct.from_dict(missing_cost_margin_pct_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


