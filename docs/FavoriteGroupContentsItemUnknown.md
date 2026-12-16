# FavoriteGroupContentsItemUnknown


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorite_id** | **str** |  | 
**id** | **str** |  | 
**tags** | **List[str]** |  | 
**type** | **str** |  | 

## Example

```python
from vrchatapi.models.favorite_group_contents_item_unknown import FavoriteGroupContentsItemUnknown

# TODO update the JSON string below
json = "{}"
# create an instance of FavoriteGroupContentsItemUnknown from a JSON string
favorite_group_contents_item_unknown_instance = FavoriteGroupContentsItemUnknown.from_json(json)
# print the JSON string representation of the object
print(FavoriteGroupContentsItemUnknown.to_json())

# convert the object into a dict
favorite_group_contents_item_unknown_dict = favorite_group_contents_item_unknown_instance.to_dict()
# create an instance of FavoriteGroupContentsItemUnknown from a dict
favorite_group_contents_item_unknown_from_dict = FavoriteGroupContentsItemUnknown.from_dict(favorite_group_contents_item_unknown_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


