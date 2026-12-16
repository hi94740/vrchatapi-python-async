# APIConfigIOSVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**major** | **int** |  | 
**minor** | **int** |  | 

## Example

```python
from vrchatapi.models.api_config_ios_version import APIConfigIOSVersion

# TODO update the JSON string below
json = "{}"
# create an instance of APIConfigIOSVersion from a JSON string
api_config_ios_version_instance = APIConfigIOSVersion.from_json(json)
# print the JSON string representation of the object
print(APIConfigIOSVersion.to_json())

# convert the object into a dict
api_config_ios_version_dict = api_config_ios_version_instance.to_dict()
# create an instance of APIConfigIOSVersion from a dict
api_config_ios_version_from_dict = APIConfigIOSVersion.from_dict(api_config_ios_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


