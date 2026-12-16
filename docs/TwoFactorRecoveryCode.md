# TwoFactorRecoveryCode


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**used** | **bool** |  | 

## Example

```python
from vrchatapi.models.two_factor_recovery_code import TwoFactorRecoveryCode

# TODO update the JSON string below
json = "{}"
# create an instance of TwoFactorRecoveryCode from a JSON string
two_factor_recovery_code_instance = TwoFactorRecoveryCode.from_json(json)
# print the JSON string representation of the object
print(TwoFactorRecoveryCode.to_json())

# convert the object into a dict
two_factor_recovery_code_dict = two_factor_recovery_code_instance.to_dict()
# create an instance of TwoFactorRecoveryCode from a dict
two_factor_recovery_code_from_dict = TwoFactorRecoveryCode.from_dict(two_factor_recovery_code_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


