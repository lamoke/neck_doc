[![Lmk logo](doc/media/neck_icon.svg)](https://github.com/lamoke/neck)

# Neck

- [English](doc/en/README.md)
- [Français](doc/fr/README.md)
- [Developer](doc/dev.md)

## Neck.exe

>Python shall be installed and added to path.

- Execute `builder/windows_builder.bat`
- Execute `builder/Neck/Neck.exe`

## Console setup

>Python shall be installed and added to path.

- Open a command console in the project directory
- ```python -m venv .venv```
- ```.venv\Scripts\activate.bat``` *(After activation, shell prompt will show the environment name, e.g., (.venv).)*
- ```python -m pip install --upgrade pip```
- ```pip install -r requirements.txt```
- ```python neck_src/main.py```
- ```deactivate``` *(If want to exit venv)*


## Pycharm setup

>Python shall be installed and added to path.

<img src="doc/media/pycharmOpenSettings.jpg" width="500"><br>
<img src="doc/media/pycharmAddLocal.jpg" width="1000"><br>
<img src="doc/media/pycharmCreateVenv.jpg" width="700"><br>
<img src="doc/media/pycharmInstallRequirements.jpg" width="1000"><br>

Then ready to run and debug
