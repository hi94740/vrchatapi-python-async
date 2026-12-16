# APIConfigConstantsInstancePopulationBracket


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max** | **int** | Maximum population of an instance in the bracket | [optional] 
**min** | **int** | Minimum population of an instance in the bracket | [optional] 

## Example

```python
from vrchatapi.models.api_config_constants_instance_population_bracket import APIConfigConstantsInstancePopulationBracket

# TODO update the JSON string below
json = "{}"
# create an instance of APIConfigConstantsInstancePopulationBracket from a JSON string
api_config_constants_instance_population_bracket_instance = APIConfigConstantsInstancePopulationBracket.from_json(json)
# print the JSON string representation of the object
print(APIConfigConstantsInstancePopulationBracket.to_json())

# convert the object into a dict
api_config_constants_instance_population_bracket_dict = api_config_constants_instance_population_bracket_instance.to_dict()
# create an instance of APIConfigConstantsInstancePopulationBracket from a dict
api_config_constants_instance_population_bracket_from_dict = APIConfigConstantsInstancePopulationBracket.from_dict(api_config_constants_instance_population_bracket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


