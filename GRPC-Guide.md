# Was ist gRPC?
[GRPC](https://de.wikipedia.org/wiki/GRPC) ist ein Protokoll zum Aufruf von Funktionen in verteilten Computersystemen über HTTP und Protocol Buffers. 
MetaAtoML nutzt gRPC für die Kommunikation zwischen den einzelenen Komponenten (Docker Containern) also z.B. dem Frontend, dem Controller und den Adaptern.
Welche Funktionen aufgerufen werden können und welche Parameter diese akzeptieren wird mittels einer Schnittstellenbeschreibungssprache festgelegt. Diese Scripte finden sich im Controller und den Adaptern, benamt nach dem Muster 

`<Controller/Adapter>_pb2.py` und `<Controller/Adapter>_pb2_grpc.py.`

**DIESE DATEIEN SIND AUTOMATISCH GENERIERT UND SOLLTEN NICHT MANUELL GEÄNDERT WERDEN**

Wie die Schnittstellenbeschreibung geändert werden kann ist unter dem Punkt "Schnittstellenbeschreibung anpassen" vermerkt.

# Beispielhafter Aufbau des Requests:
Hier beschrieben ist der Aufbau der Kommunikation vom Frontend (oder dem dummy) an den Controller wenn ein neuer Trainingsrun gestartet werden soll sowie die json Konfiguration mit der ein Adapter gestartet wird.
Übertragen werden unter anderem Informationen und Konfiguration des zu trainierenden Datensets sowie welche AutoMLs verwendet werden sollen. Diese Informationen werden damm vom Controller verarbeitet und die für einen Adapter relevanten Informationen in einem json File gespeichert. Dieses File wird dann an die Adapter gesendet die darauf basierend dann einen Run starten.
Die Parameter sind unten kommentiert, diese sind entweder Standard Datentypen oder custom Objekte.

**Note:** Dies sind **nicht** alle vorhandenen gRPC Requests. Dies dient nur zur Veranschaulichung eines prominenten Requests.

## Frontend -> Controller
Der StartAutoMLProcessRequest wird vom Frontend (oder vom dummy.py) an den Controller gesendet.
```
message StartAutoMLprocessRequest {
  string dataset = 1;                                  //Name des zu verwendenden Datensets
  MachineLearningTask task = 2;                        //Welcher Task soll absolviert werden (1 = classification, 2 = regression)
  AutoMLConfigurationTabularData tabularConfig = 3;    //Custom Objekt, siehe unten
  repeated string requiredAutoMLs = 4;                 //Namen der zu verwendenden AutoML's, der Datentyp repeated string repräsentiert ein String Array
  AutoMLRuntimeConstraints runtimeConstraints = 5;     //Custom Objekt, siehe unten
  map<string, string> fileConfiguration = 6;           //Konfiguration für panda's read_csv
  TestConfiguration testConfig = 7;                    //Custom Objekt, siehe unten
  string metric = 8;                                   //Welche Metrik optimiert werden soll (bspw. "accuracy")
}

// Konfiguration des train/test splits
message TestConfiguration {
  float split_ratio = 1;
  SplitMethod method = 2;
  int32 random_state = 3;
}

// Runtime constraints, entweder Iterationen oder Zeitlimit
message AutoMLRuntimeConstraints {
    int32 runtime_limit = 1;
    int32 max_iter = 2;
}

// Konfiguration welche Spalte optimiert werden soll sowie eine Map der Spalten und Datentypen des Datensets
message AutoMLConfigurationTabularData {
	AutoMLTarget target = 1;
	map<string, DataType> features = 2;
}

// Die Konfiguration der zu optimierenden Spalte, wird verwendet in AutoMLConfigurationTabularData
message AutoMLTarget {
    string target = 1;
    DataType type = 2;
}
```

## Controller -> Adapter
Nachdem der Controller den StartAutoMLProcessRequest gRPC call erhalten hat verarbeitet er ihn und schickt darauf hin einen gRPC call an die Adapter. Dieser Request **enthält** folgende json Konfiguration:
Mit dieser Konfiguration wird dann der einzelne Adapter aufgerufen.

```json
{
	"file_name": "titanic_train_1.csv", 
	"session_id": 2, 
	"file_location": "/app/app-data/datasets", 
	"task": 1, 
	"test_configuration": {
		"split_ratio": 0.800000011920929, 
		"method": 0, 
		"random_state": 42
	}, 
	"tabular_configuration": {
		"target": {
			"target": "Survived", 
			"type": 5
		}, 
		"features": {
			"Age": 3, 
			"PassengerId": 7, 
			"Pclass": 4, 
			"Parch": 2, 
			"Sex": 4, 
			"Name": 7, 
			"SibSp": 2, 
			"Embarked": 4, 
			"Ticket": 7, 
			"Cabin": 7, 
			"Fare": 3
		}
	}, 
	"file_configuration": {
		"sep": ","
	}, 
	"runtime_constraints": {
		"runtime_limit": 30, 
		"max_iter": 0
	}, 
	"metric": ""
}
```

# Schnittstellenbeschreibung anpassen