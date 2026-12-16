# AvatarList

A page of avatar search results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_next** | **bool** |  | 
**results** | [**List[Avatar]**](Avatar.md) |  | 
**total_count** | **int** |  | 

## Example

```python
from vrchatapi.models.avatar_list import AvatarList

# TODO update the JSON string below
json = "{}"
# create an instance of AvatarList from a JSON string
avatar_list_instance = AvatarList.from_json(json)
# print the JSON string representation of the object
print(AvatarList.to_json())

# convert the object into a dict
avatar_list_dict = avatar_list_instance.to_dict()
# create an instance of AvatarList from a dict
avatar_list_from_dict = AvatarList.from_dict(avatar_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


