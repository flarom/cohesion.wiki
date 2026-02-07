Date and time can be customized on Cohesion using [strftime](https://strftime.org/), it's used on document metadata and when dates are inserted on the document via the `/today` slash command, the `F6` keybind or the 📎 Insert menu.

## General use
| Code           | Example   | Description                               |
| :------------: | --------- | ----------------------------------------- |
| <h4>`%a`</h4>  | Wed       | Abbreviated weekday name                  |
| <h4>`%A`</h4>  | Wednesday | Full weekday name                         |
| <h4>`%w`</h4>  | 3         | Weekday as a decimal number               |
| <h4>`%d`</h4>  | 05        | Day of the month with leading zero        |
| <h4>`%-d`</h4> | 5         | Day of the month without leading zero     |
| <h4>`%B`</h4>  | June      | Full month name                           |
| <h4>`%b`</h4>  | Jun       | Abbreviated month name                    |
| <h4>`%m`</h4>  | 06        | Month as a number with leading zero       |
| <h4>`%-m`</h4> | 6         | Month as a number without leading zero    |
| <h4>`%Y`</h4>  | 2025      | Full year with century                    |
| <h4>`%y`</h4>  | 25        | Year without century, as two digits       |
| <h4>`%H`</h4>  | 14        | Hour (24-hour clock) with leading zero    |
| <h4>`%-H`</h4> | 14        | Hour (24-hour clock) without leading zero |
| <h4>`%I`</h4>  | 02        | Hour (12-hour clock) with leading zero    |
| <h4>`%-I`</h4> | 2         | Hour (12-hour clock) without leading zero |
| <h4>`%p`</h4>  | PM        | AM or PM indicator                        |
| <h4>`%M`</h4>  | 23        | Minute with leading zero                  |
| <h4>`%-M`</h4> | 23        | Minute without leading zero               |
| <h4>`%S`</h4>  | 45        | Second with leading zero                  |
| <h4>`%-S`</h4> | 45        | Second without leading zero               |

## Misc
| Code           | Example                 | Description                                              |
| :------------: | ----------------------- | -------------------------------------------------------- |
| <h4>`%f`</h4>  | 000000                  | Microsecond as a decimal number, zero-padded to 6 digits |
| <h4>`%z`</h4>  | -0300                   | UTC offset in the form `±HHMM[SS[.ffffff]]`              |
| <h4>`%Z`</h4>  | São Paulo               | Time zone name                                           |
| <h4>`%j`</h4>  | 156                     | Day of the year as a zero-padded decimal number          |
| <h4>`%-j`</h4> | 156                     | Day of the year as a decimal number.                     |
| <h4>`%U`</h4>  | 22                      | Week number of the year                                  |
| <h4>`%-U`</h4> | 22                      | Week number of the year                                  |
| <h4>`%W`</h4>  | 22                      | Week number of the year                                  |
| <h4>`%-W`</h4> | 22                      | Week number of the year                                  |
| <h4>`%c`</h4>  | Wed Jun 5 14:23:45 2025 | System date and time representation                      |
| <h4>`%x`</h4>  | 06/05/25                | System date representation                               |
| <h4>`%X`</h4>  | 14:23:45                | System time representation                               |
| <h4>`%%`</h4>  | %                       | A literal '%' character                                  |