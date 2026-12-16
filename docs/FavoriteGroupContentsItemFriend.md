# FavoriteGroupContentsItemFriend


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorite_id** | **str** |  | 
**id** | **str** |  | 
**tags** | **List[str]** |  | 
**type** | **str** |  | 

## Example

```python
from vrchatapi.models.favorite_group_contents_item_friend import FavoriteGroupContentsItemFriend

# TODO update the JSON string below
json = "{}"
# create an instance of FavoriteGroupContentsItemFriend from a JSON string
favorite_group_contents_item_friend_instance = FavoriteGroupContentsItemFriend.from_json(json)
# print the JSON string representation of the object
print(FavoriteGroupContentsItemFriend.to_json())

# convert the object into a dict
favorite_group_contents_item_friend_dict = favorite_group_contents_item_friend_instance.to_dict()
# create an instance of FavoriteGroupContentsItemFriend from a dict
favorite_group_contents_item_friend_from_dict = FavoriteGroupContentsItemFriend.from_dict(favorite_group_contents_item_friend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


