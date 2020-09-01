### Description

Turns a string into a day of the week's index.



### Syntax

`weekday_get_int(str)`

| Parameter | Description                                |
| --------- | ------------------------------------------ |
| str       | The string to convert (must be lowercase). |

**Returns:** Real



Acceptable strings:

| String    | String (short) | Returns |
| --------- | -------------- | ------- |
| sunday    | sun            | 0       |
| monday    | mon            | 1       |
| tuesday   | tue            | 2       |
| wednesday | wed            | 3       |
| thursday  | thu            | 4       |
| friday    | fri            | 5       |
| saturday  | sat            | 6       |



### Example

```GML
saved_day = weekday_get_int("friday");
```

The code above will set the variable "saved_day" to 5.



### Map

[PoshoLib](https://github.com/PoshoDev/PoshoLib/wiki) / [Posho_Dates](https://github.com/PoshoDev/PoshoLib/wiki/Posho_Dates) / weekday_get_int