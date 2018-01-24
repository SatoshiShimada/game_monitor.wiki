# Log format

- version 1.0

A line consisting of fields separated by commas.

example: `16:15:2,4,MAGENTA 4,6,12.32,546,263,3.141593,40,201,37,339,37,200,0,0,Neutral Idling`

| data | size | type |
|:-|:-|:-|
| Time | 5 - 8 `16:15:2` | string |
| ID | 1 `4`| int |
| Color and ID | `MAGENTA` or `CYAN` + `number` | string |
| FPS | 1 - 2 | int |
| Voltage | 5 | double |
| Pos x | | int |
| Pos y | | int |
| Pos theta | | double |
| Ball Pos x | | |
| Ball Pos y | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| Message(Role and action) | | string |