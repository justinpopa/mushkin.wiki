# Array Functions

Functions for managing named arrays (deprecated, use Lua tables).

**19 functions**

| Function | Description |
|----------|-------------|
| [ArrayClear](Lua-API-0.1.0-ArrayClear) | ArrayClear - Clear all entries from an array Lua: result = ArrayClear(name) |
| [ArrayCount](Lua-API-0.1.0-ArrayCount) | ArrayCount - Get the number of arrays Lua: count = ArrayCount() |
| [ArrayCreate](Lua-API-0.1.0-ArrayCreate) | ArrayCreate - Create a new named array Lua: result = ArrayCreate(name) |
| [ArrayDelete](Lua-API-0.1.0-ArrayDelete) | ArrayDelete - Delete a named array Lua: result = ArrayDelete(name) |
| [ArrayDeleteKey](Lua-API-0.1.0-ArrayDeleteKey) | ArrayDeleteKey - Delete a key from an array Lua: result = ArrayDeleteKey(name, key) eKeyDoesNotExist if key not found |
| [ArrayExists](Lua-API-0.1.0-ArrayExists) | ArrayExists - Check if an array exists Lua: exists = ArrayExists(name) |
| [ArrayExport](Lua-API-0.1.0-ArrayExport) | ArrayExport - Export array as delimited string Lua: result = ArrayExport(name, delimiter) Format: key1<delim>value1<delim>key2<delim>value2... |
| [ArrayExportKeys](Lua-API-0.1.0-ArrayExportKeys) | ArrayExportKeys - Export array keys as delimited string Lua: result = ArrayExportKeys(name, delimiter) |
| [ArrayGet](Lua-API-0.1.0-ArrayGet) | ArrayGet - Get a value from an array by key Lua: value = ArrayGet(name, key) |
| [ArrayGetFirstKey](Lua-API-0.1.0-ArrayGetFirstKey) | ArrayGetFirstKey - Get the first key in an array (alphabetically) Lua: key = ArrayGetFirstKey(name) |
| [ArrayGetLastKey](Lua-API-0.1.0-ArrayGetLastKey) | ArrayGetLastKey - Get the last key in an array (alphabetically) Lua: key = ArrayGetLastKey(name) |
| [ArrayImport](Lua-API-0.1.0-ArrayImport) | ArrayImport - Import key-value pairs from delimited string Lua: result = ArrayImport(name, values, delimiter) Format: key1<delim>value1<delim>key2<delim>value2... |
| [ArrayKeyExists](Lua-API-0.1.0-ArrayKeyExists) | ArrayKeyExists - Check if a key exists in an array Lua: exists = ArrayKeyExists(name, key) |
| [ArrayList](Lua-API-0.1.0-ArrayList) | ArrayList - Get array as a Lua table (key-value pairs) Lua: table = ArrayList(name) Returns the array as a Lua table where keys map to values. |
| [ArrayListAll](Lua-API-0.1.0-ArrayListAll) | ArrayListAll - List all array names Lua: names = ArrayListAll() |
| [ArrayListKeys](Lua-API-0.1.0-ArrayListKeys) | ArrayListKeys - List all keys in an array Lua: keys = ArrayListKeys(name) |
| [ArrayListValues](Lua-API-0.1.0-ArrayListValues) | ArrayListValues - List all values in an array Lua: values = ArrayListValues(name) |
| [ArraySet](Lua-API-0.1.0-ArraySet) | ArraySet - Set a key-value pair in an array Lua: result = ArraySet(name, key, value) eArrayDoesNotExist if array not found |
| [ArraySize](Lua-API-0.1.0-ArraySize) | ArraySize - Get the number of elements in an array Lua: size = ArraySize(name) |

---

[[Back to API Index|Lua-API-0.1.0]]