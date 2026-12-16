# InfoPushContent

The results of a content shelf's `contentSource`, as its `responseType` names them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attribution_id** | **str** |  | [optional] 
**next_cursor** | **object** |  | 
**response_type** | **str** |  | 
**results** | **List[object]** |  | 

## Example

```python
from vrchatapi.models.info_push_content import InfoPushContent

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushContent from a JSON string
info_push_content_instance = InfoPushContent.from_json(json)
# print the JSON string representation of the object
print(InfoPushContent.to_json())

# convert the object into a dict
info_push_content_dict = info_push_content_instance.to_dict()
# create an instance of InfoPushContent from a dict
info_push_content_from_dict = InfoPushContent.from_dict(info_push_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


