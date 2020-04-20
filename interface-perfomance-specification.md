# Interface performance specification

## Subsystem identified
### 1 Girmit Collecting Unit
### 2 Girmit Dispensing Unit
### 3 Garnishing Unit

|*Girmit collecting unit|Girmit dispensing unit|Garnishing unit*|
|---------|-----------|----------|
|Material interaction|√|-|
|Data interaction|-|√|
|Spatial interaction|√|√|

|*Girmit dispensing unit|Girmit collecting unit|Garnishing unit*|
|---------|-----------|----------|
|Material interaction|√|-|
|Data interaction|-|√|
|Spatial interaction|√|√|

|*Garnishing unit|Girmit collecting unit|Girmit dispensing unit*|
|---------|-----------|----------|
|Material interaction|-|√|
|Data interaction|√|-|
|Spatial interaction|√|√|


|*Girmit collecting unit|Girmit dispensing unit|Garnishing unit*|
|---------|-----------|----------|
|Material interaction|1. material-Rotating disc.2. Rotates for 10seconds.3. Moves girmit from container to channel.|-|
|Data interaction|-|1. Receives data (availability of plate)|
|Spatial interaction|1.Degrees of freedom - 2 .( 1 for rotating the disc and 1 for the linear movement of girmit)  2. No other components  are connected apart from mentined here.|1. Degrees of freedom - 0 2. No components are physically attached.|

|*Girmit dispensing unit|Girmit collecting unit|Garnishing unit*|
|---------|-----------|----------|
|Material interaction|1. material- girmit. 2. Moves from rotating disc to c channel.|1. Material - garnishing items. 2. Garnishing items directly fell into the c channel.|
|Data interaction|-|-|
|Spatial interaction|degrees of freedom - 2 ( 1 for linear movement of rotating disc and 1 for linear movement of girmit in c channel|degrees of freedom - 0|

|*Garnishing unit|Girmit collecting unit|Girmit dispensing unit*|
|---------|-----------|----------|
|Material interaction|-|1. Material - garnishing items. 2. Garnishing items directly fell into the c channel.|
|Data interaction|1. Sends data regarding presence of plate.  2. Sense availability of garnishing items.|-|
|Spatial interaction|1. Degrees of freedom - 0 2. No components are physically attached.|degrees of freedom - 0|