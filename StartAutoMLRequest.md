# Aufbau des Requests:
## frontend -> controller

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