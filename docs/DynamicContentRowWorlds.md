# DynamicContentRowWorlds


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **object** |  | 
**platform** | **str** | Usually \&quot;ThisPlatformSupported\&quot;, but can also be other values such as \&quot;all\&quot; or platform specific identifiers. | 
**avatar_specific** | **bool** |  | [optional] 
**banners_tag** | **str** |  | [optional] 
**index** | **int** |  | [optional] 
**short_name** | **object** |  | [optional] 
**sort_heading** | **str** |  | 
**sort_order** | [**OrderOption**](OrderOption.md) |  | [default to OrderOption.DESCENDING]
**sort_ownership** | **str** |  | 
**tag** | **str** | Tag to filter content for this row. Not a &#x60;Tag&#x60;: that type forbids the empty string, which this field uses for a row that is not tag-filtered. | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.dynamic_content_row_worlds import DynamicContentRowWorlds

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicContentRowWorlds from a JSON string
dynamic_content_row_worlds_instance = DynamicContentRowWorlds.from_json(json)
# print the JSON string representation of the object
print(DynamicContentRowWorlds.to_json())

# convert the object into a dict
dynamic_content_row_worlds_dict = dynamic_content_row_worlds_instance.to_dict()
# create an instance of DynamicContentRowWorlds from a dict
dynamic_content_row_worlds_from_dict = DynamicContentRowWorlds.from_dict(dynamic_content_row_worlds_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


