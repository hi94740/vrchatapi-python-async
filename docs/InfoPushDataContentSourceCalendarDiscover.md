# InfoPushDataContentSourceCalendarDiscover


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**computed_params** | **Dict[str, str]** |  | 
**method** | **str** |  | 
**pagination** | [**InfoPushDataContentSourcePagination**](InfoPushDataContentSourcePagination.md) |  | 
**param_modifiability** | **Dict[str, object]** |  | 
**schema_version** | **int** |  | 
**endpoint** | **str** |  | 
**kind** | **str** |  | 
**params** | [**InfoPushDataContentSourceCalendarDiscoverParams**](InfoPushDataContentSourceCalendarDiscoverParams.md) |  | 
**response_type** | **str** |  | 
**results_field** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_data_content_source_calendar_discover import InfoPushDataContentSourceCalendarDiscover

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataContentSourceCalendarDiscover from a JSON string
info_push_data_content_source_calendar_discover_instance = InfoPushDataContentSourceCalendarDiscover.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataContentSourceCalendarDiscover.to_json())

# convert the object into a dict
info_push_data_content_source_calendar_discover_dict = info_push_data_content_source_calendar_discover_instance.to_dict()
# create an instance of InfoPushDataContentSourceCalendarDiscover from a dict
info_push_data_content_source_calendar_discover_from_dict = InfoPushDataContentSourceCalendarDiscover.from_dict(info_push_data_content_source_calendar_discover_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


