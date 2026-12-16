# DeviceCodeStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**user** | [**CurrentUser**](CurrentUser.md) |  | [optional] 

## Example

```python
from vrchatapi.models.device_code_status import DeviceCodeStatus

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceCodeStatus from a JSON string
device_code_status_instance = DeviceCodeStatus.from_json(json)
# print the JSON string representation of the object
print(DeviceCodeStatus.to_json())

# convert the object into a dict
device_code_status_dict = device_code_status_instance.to_dict()
# create an instance of DeviceCodeStatus from a dict
device_code_status_from_dict = DeviceCodeStatus.from_dict(device_code_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


