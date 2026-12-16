# FavoriteGroupContentsItemAvatar


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorite_id** | **str** |  | 
**id** | **str** |  | 
**tags** | **List[str]** |  | 
**avatar** | [**Avatar**](Avatar.md) |  | [optional] 
**type** | **str** |  | 

## Example

```python
from vrchatapi.models.favorite_group_contents_item_avatar import FavoriteGroupContentsItemAvatar

# TODO update the JSON string below
json = "{}"
# create an instance of FavoriteGroupContentsItemAvatar from a JSON string
favorite_group_contents_item_avatar_instance = FavoriteGroupContentsItemAvatar.from_json(json)
# print the JSON string representation of the object
print(FavoriteGroupContentsItemAvatar.to_json())

# convert the object into a dict
favorite_group_contents_item_avatar_dict = favorite_group_contents_item_avatar_instance.to_dict()
# create an instance of FavoriteGroupContentsItemAvatar from a dict
favorite_group_contents_item_avatar_from_dict = FavoriteGroupContentsItemAvatar.from_dict(favorite_group_contents_item_avatar_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


