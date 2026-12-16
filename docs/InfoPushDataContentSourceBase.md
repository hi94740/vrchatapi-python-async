# InfoPushDataContentSourceBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**computed_params** | **Dict[str, str]** |  | 
**method** | **str** |  | 
**pagination** | [**InfoPushDataContentSourcePagination**](InfoPushDataContentSourcePagination.md) |  | 
**param_modifiability** | **Dict[str, object]** |  | 
**schema_version** | **int** |  | 

## Example

```python
from vrchatapi.models.info_push_data_content_source_base import InfoPushDataContentSourceBase

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataContentSourceBase from a JSON string
info_push_data_content_source_base_instance = InfoPushDataContentSourceBase.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataContentSourceBase.to_json())

# convert the object into a dict
info_push_data_content_source_base_dict = info_push_data_content_source_base_instance.to_dict()
# create an instance of InfoPushDataContentSourceBase from a dict
info_push_data_content_source_base_from_dict = InfoPushDataContentSourceBase.from_dict(info_push_data_content_source_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


