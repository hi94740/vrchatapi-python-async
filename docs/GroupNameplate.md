# GroupNameplate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nameplate_anchor** | [**GroupNameplateAnchor**](GroupNameplateAnchor.md) |  | 
**nameplate_id** | **str** |  | 
**nameplate_url** | **str** |  | 

## Example

```python
from vrchatapi.models.group_nameplate import GroupNameplate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupNameplate from a JSON string
group_nameplate_instance = GroupNameplate.from_json(json)
# print the JSON string representation of the object
print(GroupNameplate.to_json())

# convert the object into a dict
group_nameplate_dict = group_nameplate_instance.to_dict()
# create an instance of GroupNameplate from a dict
group_nameplate_from_dict = GroupNameplate.from_dict(group_nameplate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


