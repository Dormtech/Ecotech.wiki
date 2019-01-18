# Filer

## Overview 
The filer class is the devices file management class. This class is in charge of handling all file manipulation and creation done by the device.

## Language
* Python3

## Index
* [fileType](https://github.com/Dormtech/Ecotech/wiki/filer.py#fileType)
* [writeFile](https://github.com/Dormtech/Ecotech/wiki/filer.py#writeFile)
* [readCSV](https://github.com/Dormtech/Ecotech/wiki/filer.py#readCsv)
* [inputCSV](https://github.com/Dormtech/Ecotech/wiki/filer.py#inputCsv)
* [findIndex](https://github.com/Dormtech/Ecotech/wiki/filer.py#findIndex)
* [findSP](https://github.com/Dormtech/Ecotech/wiki/filer.py#findSP)
* [duplicateFile](https://github.com/Dormtech/Ecotech/wiki/filer.py#duplicateFile)

## fileType
The fileType function is used to determine the type of file you are using.

### Requirements
Input:
* fileName (string)

Output:
* fileType (string)

### Example
```python
from filer import filer

filer.fileType('setpoints.csv') #CSV files
filer.fileType('setpoints.txt') #txt files
filer.fileType('plant.png') #picture file
```
## writeFile
The writeFile function is used to write a string in a text file.

### Requirements
Input:
* fileName (string)
* contents (string)

Output:
* result (boolean)

### Example
```python
from filer import filer

filer.writeFile('day-log.txt','1000-200-34-12-422') #write string to file
```

## readCSV
The readCSV function is used to read CSV files.

### Requirements
Input:
* fileName (string)

Output:
* content (list)

### Example
```python
from filer import filer

filer.fileType('setpoints.csv') #CSV files
```

## inputCSV
The inputCSV function is used to overwrite all data on a CSV file with our own desired list.

### Requirements
Input:
* fileName (string)
* content (list)

Output:
* result (boolean)

### Example
```python
from filer import filer

filer.inputCSV('setpoints.csv',[33,222,41,43]) #input setpoints
```

## findIndex
The findIndex function is used to determine the last index used by the system in the event of a device shutdown.

### Requirements
Input:
* fileName (string)
* plantName (string)

Output:
* dayIndex (integer)

### Example
```python
from filer import filer

filer.findIndex('dayLog.txt','NortherLights']) #Find plants last know day index
```

## findSP
The findSP function is used to determine the day index setpoint's.

### Requirements
Input:
* fileName (string)
* dayIndex (integer)

Output:
* setpoints (list)

### Example
```python
from filer import filer

filer.findSP('setpoints.csv',2) #Find plants setpoint from the known day index
```

## duplicateFile
The duplicateFile function is used to duplicate any file on the machine. This function is useful for keeping network packet size small.

### Requirements
Input:
* fileName (string)
* newName(string)

Output:
* result (boolean)

### Example
```python
from filer import filer

filer.duplicateFile('maualSetpoint.csv','autoSetpoint.csv']) #duplicate csv file
filer.duplicateFile('errorLog-2010.txt','log-2010.txt']) #duplicate txt file
filer.duplicateFile('kush.png','kush-2019']) #duplicate image file
```