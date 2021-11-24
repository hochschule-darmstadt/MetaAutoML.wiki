# Aufbau des Requests:
## frontend -> controller
```
message StartAutoMLprocessRequest {
	string dataset = 1;
	MachineLearningTask task = 2;
	AutoMLConfigurationTabularData tabularConfig = 3;
	repeated string requiredAutoMLs = 4;
	AutoMLRuntimeConstraints runtimeConstraints = 5;
	map<string, string> fileConfiguration = 6;
}

message AutoMLRuntimeConstraints {
    int32 runtime_limit = 1;
    int32 max_iter = 2;
}
message AutoMLConfigurationTabularData {
	AutoMLTarget target = 1;
	map<string, DataType> features = 2;
}

message AutoMLTarget {
    string target = 1;
    DataType type = 2;
}
```

## controller -> adapter
```json
{
  "file_name": "titanic_train_1.csv",
  "file_location": "/home/alex/PycharmProjects/MetaAutoML-Controller/omaml/datasets",
  "task": 1,
  "tabular_configuration": {
    "target": {
      "target": "Survived",
      "type": 5
    },
    "features": {
      "SibSp": 2,
      "PassengerId": 7,
      "Parch": 2,
      "Age": 3,
      "Fare": 3,
      "Cabin": 7,
      "Ticket": 7,
      "Name": 7,
      "Sex": 4,
      "Embarked": 4,
      "Pclass": 4
    }
  },
  "file_configuration": {
    "sep": "," // can contain everything what pd.read_csv takes (only if the value is string)
  },
  "runtime_constraints": {
    "runtime_limit": 30,
    "max_iter": 0
  }
}
```