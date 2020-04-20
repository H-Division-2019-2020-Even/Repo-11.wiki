# Interface performance specification

## Subsystem identified
### 1 indicating  Unit
### 2 dispensing  Unit
### 3 plate handling  Unit

|*indicating  Unit|dispensing  Unit|plate handling  Unit*|
|---------|-----------|----------|
|Material interaction|-|-|
|Data interaction|yes|-|
|Spatial interaction|-|-|

|*dispensing  Unit|indicating  Unit| plate handling  Unit*|
|---------|-----------|----------|
|Material interaction|-|yes|
|Data interaction|yes|yes|
|Spatial interaction|-|yes|

|*plate handling  Unit|indicating unit|dispensing unit*|
|---------|-----------|----------|
|Material interaction|-|yes|
|Data interaction|-|yes|
|Spatial interaction|-|yes|


|*indicating  Unit|dispensing  Unit|plate handling  Unit*|
|---------|-----------|----------|
|Material interaction|-|-|
|Data interaction|gives data to serve the selected food items |-|
|Spatial interaction|-|-|

|*dispensing  Unit|indicating  Unit| plate handling  Unit*|
|---------|-----------|----------|
|Material interaction|-|1. food items fall into the plate on conveyer belt |
|Data interaction|checks the presence of the plate and sends the data |sends data to continue the process after the serving is done|
|Spatial interaction|-|degrees of freedom - 1(rotation of the dispensing unit)|

|*plate handling  Unit|indicating unit|dispensing unit*|
|---------|-----------|----------|
|Material interaction|-|recieves the food item from the container|
|Data interaction|-|recieves data to continue the process after serving|
|Spatial interaction|-|degrees of freedom - 1(rotation of the conveyer belt in clockwise direction)|