# APIConfigConstantsInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**population_brackets** | [**APIConfigConstantsInstancePopulationBrackets**](APIConfigConstantsInstancePopulationBrackets.md) |  | [optional] 

## Example

```python
from vrchatapi.models.api_config_constants_instance import APIConfigConstantsInstance

# TODO update the JSON string below
json = "{}"
# create an instance of APIConfigConstantsInstance from a JSON string
api_config_constants_instance_instance = APIConfigConstantsInstance.from_json(json)
# print the JSON string representation of the object
print(APIConfigConstantsInstance.to_json())

# convert the object into a dict
api_config_constants_instance_dict = api_config_constants_instance_instance.to_dict()
# create an instance of APIConfigConstantsInstance from a dict
api_config_constants_instance_from_dict = APIConfigConstantsInstance.from_dict(api_config_constants_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


