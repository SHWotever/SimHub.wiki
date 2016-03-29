## Script file

Create a new `ini` file in  `NCalcScripts` folder it will automatically loaded at ACHub startup

## Script structure and execution

Script is a ini like file, each section represents an instruction

Exemple of variable déclaration
```ini
[Variable]
name='currentgear'
value=[DataCorePlugin.GameData.NewData.Gear]
```
Each value after the `=` is an NCalc expression (https://ncalc.codeplex.com/)

Script is executed just before displaying screens and so can access to all the values available

### Ncalc reference

### Instructions reference

#### Creating variable : [Variable]

Description :
Creates a new script variable which will available later in the script

Exemple : 
```ini
[Variable]
name='currentgear'
value=[DataCorePlugin.GameData.NewData.Gear]
```
Syntax :
* name : name of variable to create, they will be after available with `context.` prefix
* value : value of the variable

