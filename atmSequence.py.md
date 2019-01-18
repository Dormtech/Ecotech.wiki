## Overview
This is the atmSequence API for the machine. This API is in charge of handeling all atmosphere related sequences the machine might need to perform.

## Language
* Python3

## index
* [atmMain](https://github.com/Dormtech/Ecotech/wiki/atmSequence.py#atmMain)

## atmMain
The atmMain function is used to control the machines atmosphere. This function has been tailored to control our machine to the optimal conditions.

### Requirements
Input:
* humiditySP (integer)
* carbonSP (integer)
* tempatureSP (integer)
* light (integer)
* elecSP (integer)
* ser (serial instance)

Output:
* result (boolean)

### Example
```python
from atmSequence import atmosphere

humiditySP = 40
carbonSP = 20
tempatureSP = 30
mainLight = 75
potLight1 = 50
potLight2 = 50
potLight3 = 50
elecSP = 30
ser = network.openSerial()
atmosphere().atmMain(humiditySP,carbonSP,tempatureSP,mainLight,potLight1,potLight2,potLight3,elecSP,ser)
```