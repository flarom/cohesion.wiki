Date and time can be customized on Cohesion using [strftime](https://strftime.org/), it's used on document metadata and when dates are inserted on the document via the `/today` slash command, the `F6` keybind or the 📎 Insert menu.

## General use
| Code           | Example   | Description                               |
| :------------: | --------- | ----------------------------------------- |
| <h3>`%a`</h3>  | Wed       | Abbreviated weekday name                  |
| <h3>`%A`</h3>  | Wednesday | Full weekday name                         |
| <h3>`%w`</h3>  | 3         | Weekday as a decimal number               |
| <h3>`%d`</h3>  | 05        | Day of the month with leading zero        |
| <h3>`%-d`</h3> | 5         | Day of the month without leading zero     |
| <h3>`%B`</h3>  | June      | Full month name                           |
| <h3>`%b`</h3>  | Jun       | Abbreviated month name                    |
| <h3>`%m`</h3>  | 06        | Month as a number with leading zero       |
| <h3>`%-m`</h3> | 6         | Month as a number without leading zero    |
| <h3>`%Y`</h3>  | 2025      | Full year with century                    |
| <h3>`%y`</h3>  | 25        | Year without century, as two digits       |
| <h3>`%H`</h3>  | 14        | Hour (24-hour clock) with leading zero    |
| <h3>`%-H`</h3> | 14        | Hour (24-hour clock) without leading zero |
| <h3>`%I`</h3>  | 02        | Hour (12-hour clock) with leading zero    |
| <h3>`%-I`</h3> | 2         | Hour (12-hour clock) without leading zero |
| <h3>`%p`</h3>  | PM        | AM or PM indicator                        |
| <h3>`%M`</h3>  | 23        | Minute with leading zero                  |
| <h3>`%-M`</h3> | 23        | Minute without leading zero               |
| <h3>`%S`</h3>  | 45        | Second with leading zero                  |
| <h3>`%-S`</h3> | 45        | Second without leading zero               |

## Misc
| Code           | Example                 | Description                                              |
| :------------: | ----------------------- | -------------------------------------------------------- |
| <h3>`%f`</h3>  | 000000                  | Microsecond as a decimal number, zero-padded to 6 digits |
| <h3>`%z`</h3>  | -0300                   | UTC offset in the form `±HHMM[SS[.ffffff]]`              |
| <h3>`%Z`</h3>  | São Paulo               | Time zone name                                           |
| <h3>`%j`</h3>  | 156                     | Day of the year as a zero-padded decimal number          |
| <h3>`%-j`</h3> | 156                     | Day of the year as a decimal number.                     |
| <h3>`%U`</h3>  | 22                      | Week number of the year                                  |
| <h3>`%-U`</h3> | 22                      | Week number of the year                                  |
| <h3>`%W`</h3>  | 22                      | Week number of the year                                  |
| <h3>`%-W`</h3> | 22                      | Week number of the year                                  |
| <h3>`%c`</h3>  | Wed Jun 5 14:23:45 2025 | System date and time representation                      |
| <h3>`%x`</h3>  | 06/05/25                | System date representation                               |
| <h3>`%X`</h3>  | 14:23:45                | System time representation                               |
| <h3>`%%`</h3>  | %                       | A literal '%' character                                  |