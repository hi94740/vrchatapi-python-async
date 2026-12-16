# DynamicContentRowBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **object** |  | 
**platform** | **str** | Usually \&quot;ThisPlatformSupported\&quot;, but can also be other values such as \&quot;all\&quot; or platform specific identifiers. | 

## Example

```python
from vrchatapi.models.dynamic_content_row_base import DynamicContentRowBase

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicContentRowBase from a JSON string
dynamic_content_row_base_instance = DynamicContentRowBase.from_json(json)
# print the JSON string representation of the object
print(DynamicContentRowBase.to_json())

# convert the object into a dict
dynamic_content_row_base_dict = dynamic_content_row_base_instance.to_dict()
# create an instance of DynamicContentRowBase from a dict
dynamic_content_row_base_from_dict = DynamicContentRowBase.from_dict(dynamic_content_row_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


