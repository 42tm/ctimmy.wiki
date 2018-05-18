Welcome to the ctimmy wiki!

For most of syntax, see [Timmy Pascal](https://github.com/42tm/timmy/blob/master/README.md)

## Latest commit changes (`master` branch):

### Changed contents:

|In Timmy|In ctimmy|Description|
|:-----:|:-----:|---|
|`TTimmy = Object`|`class timmy`||
|`PStr = ^String;`|:x:|Use `std::string *` directly|
|`PStrArray = Array of PStr;`|`std::vector<std::string *> pStrArray`||
|`Function CompareStrArrays(ArrayA, ArrayB: TStrArray): Boolean;`|:x:|Use `operator==` to compare instead|
|`Constructor TTimmy.Init()`|`timmy::timmy()`||
|`nOfEntries : Integer`|`size_t nOfEntries`|Compatible with `.size()`|
|`Function Remove (AIndex: Integer): Integer;`|`int remove(size_t);`||

