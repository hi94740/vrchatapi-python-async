# FavoriteGroupContentsItem

A favorite alongside the object it points at. The object appears under a property named for the favorite's type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorite_id** | **str** |  | 
**id** | **str** |  | 
**tags** | **List[str]** |  | 
**avatar** | [**Avatar**](Avatar.md) |  | [optional] 
**type** | **str** |  | 
**world** | [**FavoriteGroupWorld**](FavoriteGroupWorld.md) |  | [optional] 

## Example

```python
from vrchatapi.models.favorite_group_contents_item import FavoriteGroupContentsItem

# TODO update the JSON string below
json = "{}"
# create an instance of FavoriteGroupContentsItem from a JSON string
favorite_group_contents_item_instance = FavoriteGroupContentsItem.from_json(json)
# print the JSON string representation of the object
print(FavoriteGroupContentsItem.to_json())

# convert the object into a dict
favorite_group_contents_item_dict = favorite_group_contents_item_instance.to_dict()
# create an instance of FavoriteGroupContentsItem from a dict
favorite_group_contents_item_from_dict = FavoriteGroupContentsItem.from_dict(favorite_group_contents_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


