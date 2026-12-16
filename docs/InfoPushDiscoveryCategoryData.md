# InfoPushDiscoveryCategoryData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_list** | [**DynamicContentRow**](DynamicContentRow.md) |  | 
**image_url** | **str** |  | 
**name** | **object** |  | [optional] 
**rows** | **int** | Number of rows to render. | 
**thumbnail_image_url** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_discovery_category_data import InfoPushDiscoveryCategoryData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDiscoveryCategoryData from a JSON string
info_push_discovery_category_data_instance = InfoPushDiscoveryCategoryData.from_json(json)
# print the JSON string representation of the object
print(InfoPushDiscoveryCategoryData.to_json())

# convert the object into a dict
info_push_discovery_category_data_dict = info_push_discovery_category_data_instance.to_dict()
# create an instance of InfoPushDiscoveryCategoryData from a dict
info_push_discovery_category_data_from_dict = InfoPushDiscoveryCategoryData.from_dict(info_push_discovery_category_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


