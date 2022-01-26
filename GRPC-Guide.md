# Was ist gRPC?
[GRPC](https://en.wikipedia.org/wiki/GRPC) ist a protocol for remotely callinf functions in distributed computer systems over HTTP and protocol buffers. 
MetaAutoML uses gRPC for the communication between its components (Docker containers) so e.g. the frontend, the controller and the adapters.
Which functions can be called aswell as their parameters is specified in a interface description language. These scripts can be found in the controllers and adapters and are named like

`<Controller/Adapter>_pb2.py` and `<Controller/Adapter>_pb2_grpc.py.`

**THESE FILES ARE AUTOMATICALLY GENERATED AND SHOULD NEVER BE CHANGED MANUALLY**

How this interface can be changed is described under "Change interface description".

# Example request:
Described here is the communication between the frontend (or the frontend dummy) and the controller and the controller and its adapters when a new training run is started. It details the gRPC request sent by the frontend to the contoller and the run configuration for the adapter sent from the controller to a AutoML adapter (in this case Auto-PyTorch).
The data sent from frontend to controller consists among other things of information about the dataset to train or which adapters to use. All relevant information for the adapters then get processed by the controller and formatted into a .json format. This json data is detailed below, it gets sent by another gRPC request from the controller to the adapters which then start a run based on this job data.

The parameters which can be sent by gRPC can be either standard data types (like string or int) or custom datatypes (messages) which have to be specified separately both are detailed below.

**Note:** These are **not** all gRPC requests used by MetaAutoML. This is just an example of the gRPC specification.

## Frontend -> Controller
The StartAutoMLProcessRequest is sent by the frontend (or the dummy.py) to the controller. This specification stems from the `Controller.proto` file.
```
message StartAutoMLprocessRequest {
  string dataset = 1;                                  //Name of the dataset to use
  MachineLearningTask task = 2;                        //Which task should be done (1 = classification, 2 = regression)
  AutoMLConfigurationTabularData tabularConfig = 3;    //Custom object, see below
  repeated string requiredAutoMLs = 4;                 //Names of the AutoMLs to use. repeated string represents a string array
  AutoMLRuntimeConstraints runtimeConstraints = 5;     //Custom object, see below
  map<string, string> fileConfiguration = 6;           //Configuration for panda's read_csv
  TestConfiguration testConfig = 7;                    //Custom object, see below
  string metric = 8;                                   //Which metric shall be optimized (e.g. "accuracy")
}

// Configuration of the train/test split
message TestConfiguration {
  float split_ratio = 1;
  SplitMethod method = 2;
  int32 random_state = 3;
}

// Runtime constraints, either iterations or time limit
message AutoMLRuntimeConstraints {
    int32 runtime_limit = 1;
    int32 max_iter = 2;
}

// Configuration which column should be trained aswell as a map of all columns and their data types
message AutoMLConfigurationTabularData {
	AutoMLTarget target = 1;
	map<string, DataType> features = 2;
}

// Detailed configuration of the target and its datatype. Used by AutoMLConfigurationTabularData
message AutoMLTarget {
    string target = 1;
    DataType type = 2;
}
```

## Controller -> Adapter
After the controller recieves the StartAutoMLProcessRequest gRPC call it processes the contained information and sends it to the specified Adapters.
This is done using another gRPC call. This call **contains** the following json configuration:
This configurations contains all parameters needed by the adapter.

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

# Change interface description
To change this interface or add new parameters the `*_pb2_*` files have to be regenerated and replaced this is done as follows:

## 1 Change the proto files
Firstly the `.proto` files have to be changed with the desired adjustments. These files can be found in [/util/MetaAutoML-Diverse/Helper/RPC](https://github.com/hochschule-darmstadt/MetaAutoML-Diverse/tree/main/Helper/RPC). `Controller.proto` contains the communication specification between the frontend and the controller. `Adapter.proto` contains the communication between the controller and the adapters.

These files are easily readable (the code example under Frontend -> Controller is an excerpt of the Controller.proto file) and can be changed.

## 2 Regenerate the gRPC files
After changing the proto files run the `GenerateRPC.cmd` batch file.
This file executes two commands (one for the controller files one for the adapters) to generate the gRPC files and places them into the /adapter and /controller subfolders. 

## 3 Replace the old gRPC files
Copy the generated files into their locations within the adapters, the controller and the frontend dummy.

## 4 Provide the proto file to the frontend
The BlazorBoilderplate frontend does not use the generated gRPC files but instead uses its own copy of the Controller.proto.
Therefore, to make the frontend use the changed configuration copy the Controller.proto file to [https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/master/src/Shared/BlazorBoilerplate.Constants/Protos](https://github.com/hochschule-darmstadt/MetaAutoML-Frontend/tree/master/src/Shared/BlazorBoilerplate.Constants/Protos).

