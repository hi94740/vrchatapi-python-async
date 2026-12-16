# APIConfigConstantsInstancePopulationBrackets


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**crowded** | [**APIConfigConstantsInstancePopulationBracket**](APIConfigConstantsInstancePopulationBracket.md) |  | [optional] 
**few** | [**APIConfigConstantsInstancePopulationBracket**](APIConfigConstantsInstancePopulationBracket.md) |  | [optional] 
**many** | [**APIConfigConstantsInstancePopulationBracket**](APIConfigConstantsInstancePopulationBracket.md) |  | [optional] 

## Example

```python
from vrchatapi.models.api_config_constants_instance_population_brackets import APIConfigConstantsInstancePopulationBrackets

# TODO update the JSON string below
json = "{}"
# create an instance of APIConfigConstantsInstancePopulationBrackets from a JSON string
api_config_constants_instance_population_brackets_instance = APIConfigConstantsInstancePopulationBrackets.from_json(json)
# print the JSON string representation of the object
print(APIConfigConstantsInstancePopulationBrackets.to_json())

# convert the object into a dict
api_config_constants_instance_population_brackets_dict = api_config_constants_instance_population_brackets_instance.to_dict()
# create an instance of APIConfigConstantsInstancePopulationBrackets from a dict
api_config_constants_instance_population_brackets_from_dict = APIConfigConstantsInstancePopulationBrackets.from_dict(api_config_constants_instance_population_brackets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


