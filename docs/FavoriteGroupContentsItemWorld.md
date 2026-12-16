# FavoriteGroupContentsItemWorld


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorite_id** | **str** |  | 
**id** | **str** |  | 
**tags** | **List[str]** |  | 
**type** | **str** |  | 
**world** | [**FavoriteGroupWorld**](FavoriteGroupWorld.md) |  | [optional] 

## Example

```python
from vrchatapi.models.favorite_group_contents_item_world import FavoriteGroupContentsItemWorld

# TODO update the JSON string below
json = "{}"
# create an instance of FavoriteGroupContentsItemWorld from a JSON string
favorite_group_contents_item_world_instance = FavoriteGroupContentsItemWorld.from_json(json)
# print the JSON string representation of the object
print(FavoriteGroupContentsItemWorld.to_json())

# convert the object into a dict
favorite_group_contents_item_world_dict = favorite_group_contents_item_world_instance.to_dict()
# create an instance of FavoriteGroupContentsItemWorld from a dict
favorite_group_contents_item_world_from_dict = FavoriteGroupContentsItemWorld.from_dict(favorite_group_contents_item_world_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


