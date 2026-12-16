# InfoPushDataContentSourceUnknown


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**computed_params** | **Dict[str, str]** |  | 
**method** | **str** |  | 
**pagination** | [**InfoPushDataContentSourcePagination**](InfoPushDataContentSourcePagination.md) |  | 
**param_modifiability** | **Dict[str, object]** |  | 
**schema_version** | **int** |  | 
**attribution_response_field** | **str** |  | [optional] 
**endpoint** | **str** |  | 
**kind** | **str** |  | 
**params** | **Dict[str, object]** |  | 
**response_type** | **str** |  | 
**results_field** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_data_content_source_unknown import InfoPushDataContentSourceUnknown

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataContentSourceUnknown from a JSON string
info_push_data_content_source_unknown_instance = InfoPushDataContentSourceUnknown.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataContentSourceUnknown.to_json())

# convert the object into a dict
info_push_data_content_source_unknown_dict = info_push_data_content_source_unknown_instance.to_dict()
# create an instance of InfoPushDataContentSourceUnknown from a dict
info_push_data_content_source_unknown_from_dict = InfoPushDataContentSourceUnknown.from_dict(info_push_data_content_source_unknown_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


