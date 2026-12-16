# DeviceAuthApproveResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 

## Example

```python
from vrchatapi.models.device_auth_approve_response import DeviceAuthApproveResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceAuthApproveResponse from a JSON string
device_auth_approve_response_instance = DeviceAuthApproveResponse.from_json(json)
# print the JSON string representation of the object
print(DeviceAuthApproveResponse.to_json())

# convert the object into a dict
device_auth_approve_response_dict = device_auth_approve_response_instance.to_dict()
# create an instance of DeviceAuthApproveResponse from a dict
device_auth_approve_response_from_dict = DeviceAuthApproveResponse.from_dict(device_auth_approve_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


