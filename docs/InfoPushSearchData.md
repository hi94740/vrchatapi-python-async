# InfoPushSearchData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **object** |  | 
**search** | [**InfoPushDataSearch**](InfoPushDataSearch.md) |  | 

## Example

```python
from vrchatapi.models.info_push_search_data import InfoPushSearchData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushSearchData from a JSON string
info_push_search_data_instance = InfoPushSearchData.from_json(json)
# print the JSON string representation of the object
print(InfoPushSearchData.to_json())

# convert the object into a dict
info_push_search_data_dict = info_push_search_data_instance.to_dict()
# create an instance of InfoPushSearchData from a dict
info_push_search_data_from_dict = InfoPushSearchData.from_dict(info_push_search_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


