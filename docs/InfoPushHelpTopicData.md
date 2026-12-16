# InfoPushHelpTopicData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon_image_url** | **str** |  | 
**name** | **object** |  | 
**tooltip_description** | **object** |  | 
**description** | **object** |  | 
**image_url** | **str** |  | [optional] 
**ips_query** | [**InfoPushIpsQuery**](InfoPushIpsQuery.md) |  | 
**is_new** | **bool** |  | 
**thumbnail_image_url** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_help_topic_data import InfoPushHelpTopicData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushHelpTopicData from a JSON string
info_push_help_topic_data_instance = InfoPushHelpTopicData.from_json(json)
# print the JSON string representation of the object
print(InfoPushHelpTopicData.to_json())

# convert the object into a dict
info_push_help_topic_data_dict = info_push_help_topic_data_instance.to_dict()
# create an instance of InfoPushHelpTopicData from a dict
info_push_help_topic_data_from_dict = InfoPushHelpTopicData.from_dict(info_push_help_topic_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


