# AmICitedChannelSpendBucket

Money and clicks under one month (``YYYY-MM``) or one detail.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**spend_micros** | **int** |  | 
**clicks** | **int** | From imported rows only; invoices have none | 

## Example

```python
from flowhunt.models.am_i_cited_channel_spend_bucket import AmICitedChannelSpendBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedChannelSpendBucket from a JSON string
am_i_cited_channel_spend_bucket_instance = AmICitedChannelSpendBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedChannelSpendBucket.to_json())

# convert the object into a dict
am_i_cited_channel_spend_bucket_dict = am_i_cited_channel_spend_bucket_instance.to_dict()
# create an instance of AmICitedChannelSpendBucket from a dict
am_i_cited_channel_spend_bucket_from_dict = AmICitedChannelSpendBucket.from_dict(am_i_cited_channel_spend_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


