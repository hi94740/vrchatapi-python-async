# InfoPushUrlConsentScreenData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disclaimer_text** | **str** |  | 
**domain_list** | [**List[InfoPushDataDomain]**](InfoPushDataDomain.md) |  | 
**world_tag** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_url_consent_screen_data import InfoPushUrlConsentScreenData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushUrlConsentScreenData from a JSON string
info_push_url_consent_screen_data_instance = InfoPushUrlConsentScreenData.from_json(json)
# print the JSON string representation of the object
print(InfoPushUrlConsentScreenData.to_json())

# convert the object into a dict
info_push_url_consent_screen_data_dict = info_push_url_consent_screen_data_instance.to_dict()
# create an instance of InfoPushUrlConsentScreenData from a dict
info_push_url_consent_screen_data_from_dict = InfoPushUrlConsentScreenData.from_dict(info_push_url_consent_screen_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


