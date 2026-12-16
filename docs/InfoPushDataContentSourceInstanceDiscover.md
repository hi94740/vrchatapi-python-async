# InfoPushDataContentSourceInstanceDiscover


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**computed_params** | **Dict[str, str]** |  | 
**method** | **str** |  | 
**pagination** | [**InfoPushDataContentSourcePagination**](InfoPushDataContentSourcePagination.md) |  | 
**param_modifiability** | **Dict[str, object]** |  | 
**schema_version** | **int** |  | 
**attribution_response_field** | **str** |  | 
**endpoint** | **str** |  | 
**kind** | **str** |  | 
**params** | [**InfoPushDataContentSourceInstanceDiscoverParams**](InfoPushDataContentSourceInstanceDiscoverParams.md) |  | 
**response_type** | **str** |  | 
**results_field** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_data_content_source_instance_discover import InfoPushDataContentSourceInstanceDiscover

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataContentSourceInstanceDiscover from a JSON string
info_push_data_content_source_instance_discover_instance = InfoPushDataContentSourceInstanceDiscover.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataContentSourceInstanceDiscover.to_json())

# convert the object into a dict
info_push_data_content_source_instance_discover_dict = info_push_data_content_source_instance_discover_instance.to_dict()
# create an instance of InfoPushDataContentSourceInstanceDiscover from a dict
info_push_data_content_source_instance_discover_from_dict = InfoPushDataContentSourceInstanceDiscover.from_dict(info_push_data_content_source_instance_discover_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


