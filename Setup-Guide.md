## Setup
You will need to have Python installed. If you don't, you can download Python 3 for [Windows](https://www.python.org/downloads/windows/) or [MacOs](https://www.python.org/downloads/mac-osx/) depending on your machine. You will need either at least `Python 3.5` or at least `Python 2.7`. 

It is recommended to install dependencies for this project in a virtual environment. Python 3 comes with `venv`, while Python 2 needs `virtualenv`. Instructions here are from [Flask's docs](https://flask.palletsprojects.com/en/1.1.x/installation/#python-version).

### Create an environment
On Unix machines, run the following in the project folder:

```
$ mkdir venv
$ python3 -m venv venv
```

On Windows, run the following in the project folder (Powershell):
```
> mkdir venv
> py -3 -m venv venv
```

If you are using Python 2, run this instead:
```
$ mkdir venv
$ python2 -m virtualenv venv
```

### Activate the environment
Before installing dependencies, activate the created environment:
```
$ . venv/bin/activate
```

On Windows:
```
> venv\Scripts\activate
```
Additional Windows (Powershell) Note:
If you are given the error message: 
- venv\Scripts\Activate.ps1 cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.

try this before running the above command again:
```
> Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```
but remember to revert the Execution Policy when you are done running the script with: 
```
> Set-ExecutionPolicy Restricted -Scope CurrentUser
```

### Install dependencies
Within the activated environment, run the following command to install dependencies (Windows/Unix):
```
$ pip install -r requirements.txt
```

This will install Flask with optional dependencies in your activated environment. If you do not need optional dependencies listed in the requirements file, you can edit `requirements.txt` before installing.

### Before Running
If you are running the application for the first time, you will need to initialize the database. Run the following to initialize the database:
```
$ flask init-db
```