# DeviceAuthInfoGeolocation

The approximate location of the device that created the code.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**city** | **str** |  | 
**country** | **str** |  | 
**region** | **str** |  | 
**region_code** | **str** |  | 

## Example

```python
from vrchatapi.models.device_auth_info_geolocation import DeviceAuthInfoGeolocation

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceAuthInfoGeolocation from a JSON string
device_auth_info_geolocation_instance = DeviceAuthInfoGeolocation.from_json(json)
# print the JSON string representation of the object
print(DeviceAuthInfoGeolocation.to_json())

# convert the object into a dict
device_auth_info_geolocation_dict = device_auth_info_geolocation_instance.to_dict()
# create an instance of DeviceAuthInfoGeolocation from a dict
device_auth_info_geolocation_from_dict = DeviceAuthInfoGeolocation.from_dict(device_auth_info_geolocation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


