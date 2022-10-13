# Coding Guidelines

# Python

In this project, we want to follow the [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
Deviations or concretisations from the PEP8 will be listed below
<br>
* [x] Use Tab to intend
* [x] Variable and function names are writen in the **lower\_case\_with\_underscores**`style, example: user_id or get_dataset()`
* [x] Class names are writen in **CapWords** style, example: AdapterManager
* [x] One file per class normally, the file is to be named the same as the class, example AdapterManager class => AdapterManager.py file name
* [x] private variables use the double \_ as prefix, and are access protected by getter setter methods if required outside of the class, example: \_\_training\_id
* [x] Function signature and variables shall declarative datatypes, example \_\_training\_id: str
* [x] Every class and function is to be commented with a docstring. When using """ below a class or method, the autoDocstring plugin will auto generate the docstring
    * [x] Class use a summary docstring

![img_0.png](.media/img_0.png)

* [x] Function docstring document everything that enters and exits a function

![img_1.png](.media/img_1.png)
<br>
## C#

The C# components of this project follow the [C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
A sumary will be listed below
<br>
* [x] Classes, Properties and Methods names are writen in **PascalCase** `style, example: GetDataset()`
* [x] One file per class normally, the file is to be named the same as the class, example AdapterManager class => AdapterManager.cs file name
* [x] private variables use the **camelCase** style and add \_ as prefix, example: \_training\_id
* [x] Every class and function is to be commented following the commenting convention. Using /// above a class or method will automatically generate the comment block.
    * [x] Class use a summary comment

![img_2.png](.media/img_2.png)

* [x] Methods comment documents everything that enters and exits a method

![img_3.png](.media/img_3.png)