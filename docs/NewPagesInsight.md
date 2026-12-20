# NewPagesInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**history_start** | **str** |  | [optional] 
**rows** | [**List[NewPageItem]**](NewPageItem.md) |  | 

## Example

```python
from flowhunt.models.new_pages_insight import NewPagesInsight

# TODO update the JSON string below
json = "{}"
# create an instance of NewPagesInsight from a JSON string
new_pages_insight_instance = NewPagesInsight.from_json(json)
# print the JSON string representation of the object
print(NewPagesInsight.to_json())

# convert the object into a dict
new_pages_insight_dict = new_pages_insight_instance.to_dict()
# create an instance of NewPagesInsight from a dict
new_pages_insight_from_dict = NewPagesInsight.from_dict(new_pages_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


