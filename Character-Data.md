# Character Data

Character data is used to represent non-numeric data such as letters and symbols.  Character data is actually represented as numeric information under the covers. Note: The type names that start with a __ character are considered non-standard types.

|Type Name   |Bytes   |Alias   |Range   |
|:---:|:---:|:---:|:---:|
|char   |1   |none   |–128 to 127 by default 0 to 255 when compiled by using /J   |
|signed char   |1   |none   |-128 to 127   |
|unsigned char   |1   |none   |0 to 255   |
|wchar_t, char16_t, and char32_t   |2 or 4   |__wchar_t   |0 to 65,535 (wchar_t & char16_t), 0 to 4,294,967,295 (char32_t)   |
