# DeviceAuthInfo

Where and when a device code was created.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **int** |  | 
**geolocation** | [**DeviceAuthInfoGeolocation**](DeviceAuthInfoGeolocation.md) |  | 

## Example

```python
from vrchatapi.models.device_auth_info import DeviceAuthInfo

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceAuthInfo from a JSON string
device_auth_info_instance = DeviceAuthInfo.from_json(json)
# print the JSON string representation of the object
print(DeviceAuthInfo.to_json())

# convert the object into a dict
device_auth_info_dict = device_auth_info_instance.to_dict()
# create an instance of DeviceAuthInfo from a dict
device_auth_info_from_dict = DeviceAuthInfo.from_dict(device_auth_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


