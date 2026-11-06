# AmICitedWeeklyReturningShare

One ISO week's order count, split by new vs returning customers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**iso_year** | **int** |  | 
**iso_week** | **int** |  | 
**returning_orders** | **int** |  | 
**total_orders** | **int** |  | 
**returning_share** | **float** | Null for a week with no orders: there is nothing to take a share of. | 

## Example

```python
from flowhunt.models.am_i_cited_weekly_returning_share import AmICitedWeeklyReturningShare

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWeeklyReturningShare from a JSON string
am_i_cited_weekly_returning_share_instance = AmICitedWeeklyReturningShare.from_json(json)
# print the JSON string representation of the object
print(AmICitedWeeklyReturningShare.to_json())

# convert the object into a dict
am_i_cited_weekly_returning_share_dict = am_i_cited_weekly_returning_share_instance.to_dict()
# create an instance of AmICitedWeeklyReturningShare from a dict
am_i_cited_weekly_returning_share_from_dict = AmICitedWeeklyReturningShare.from_dict(am_i_cited_weekly_returning_share_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


