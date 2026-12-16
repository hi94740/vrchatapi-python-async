# InstanceCount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**as_of** | **datetime** |  | 
**events** | **int** |  | 
**friend_icons** | **List[object]** |  | 
**friends** | **int** |  | 
**friends_entry_id** | **str** | The ID of a &#x60;ContentShelf&#x60; entry, whose results &#x60;getInfoPushContent&#x60; returns. | 
**instances** | **int** |  | 

## Example

```python
from vrchatapi.models.instance_count import InstanceCount

# TODO update the JSON string below
json = "{}"
# create an instance of InstanceCount from a JSON string
instance_count_instance = InstanceCount.from_json(json)
# print the JSON string representation of the object
print(InstanceCount.to_json())

# convert the object into a dict
instance_count_dict = instance_count_instance.to_dict()
# create an instance of InstanceCount from a dict
instance_count_from_dict = InstanceCount.from_dict(instance_count_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


