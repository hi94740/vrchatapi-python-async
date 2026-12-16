# FavoriteGroupContentsItemBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorite_id** | **str** |  | 
**id** | **str** |  | 
**tags** | **List[str]** |  | 

## Example

```python
from vrchatapi.models.favorite_group_contents_item_base import FavoriteGroupContentsItemBase

# TODO update the JSON string below
json = "{}"
# create an instance of FavoriteGroupContentsItemBase from a JSON string
favorite_group_contents_item_base_instance = FavoriteGroupContentsItemBase.from_json(json)
# print the JSON string representation of the object
print(FavoriteGroupContentsItemBase.to_json())

# convert the object into a dict
favorite_group_contents_item_base_dict = favorite_group_contents_item_base_instance.to_dict()
# create an instance of FavoriteGroupContentsItemBase from a dict
favorite_group_contents_item_base_from_dict = FavoriteGroupContentsItemBase.from_dict(favorite_group_contents_item_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


