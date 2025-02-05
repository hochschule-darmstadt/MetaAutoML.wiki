# Performance
In order to test performance of the application's backend, a simple profiling solution was implemented.
As of now, there are only performance tests for the backend controller and none for the adapters or the frontend.


## Profiling
We used the [pyinstrument](https://github.com/joerick/pyinstrument) library to profile our backend. For more information on the pyinstrument library refer to its official [documentation](https://pyinstrument.readthedocs.io/en/latest/).
To run performance profiling for the backend, the `profiling.py` script in the `controller/profiling/` directory can be used.
It already contains the needed wiring/code injections to test the functions of the controller without running the whole application.

### Profiling a new function
In order to profile a new function you can use the `Profiling` class inside the `profiling.py` script. 
When you use a `with` statement with the `Profiling` class, everything inside that block will be profiled, including all function calls.
Example:
```python
with Profiling():
    print("Everything inside this block will be profiled")
```

The `Profiling` class will create a new profiler and start the profiling before the execution of the rest of the block. Afterward, it will stop the profiling, print the results to the console and open an interactive graph in the browser.

To make use of the code injection, you can use the already existing functions as a reference. Example: 
```python
@inject
def get_home_overview_information(
    get_home_overview_information_request: "GetHomeOverviewInformationRequest",
    user_manager: UserManager=Provide[Application.managers.user_manager]
):
    with Profiling():
        response = user_manager.get_home_overview_information(get_home_overview_information_request)

    print(response)
```

Now you can call this function from `main()` like this:
```python
def main():
    get_home_overview_information(get_home_overview_information_request=GetHomeOverviewInformationRequest(user_id=USER_ID))
```

### Run the profiling
If you use VSCode, you can go to the **Run and debug** tab and choose either **Win Profiling Test** or **UNIX Profiling Test**, depending on your system. If not, you may have to set the environment variables found in the [launch.json](https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/controller/.vscode/launch.json) manually.

## Future Work
* The first load of a page often takes a bit longer
  * This also appears to happen when reloading the page
* On some pages, the frontend appears to request the same data multiple times (e.g. dataset page)
* Extend performance testing to the frontend
* Adapt proper pagination for more tables