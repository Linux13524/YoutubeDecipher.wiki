Every Subfunction has an input string (the signature). Some may also have an argument (integer).

## Reverse:
Reverses the signature

**js**:
```javascript
signature.reverse()
```
**c++**:
```cpp
std::reverse(signature->begin(), signature->end())
```

## Splice:
Removes a part of the signature (beginning to arguments position)

**js**: 
```javascript
signature.splice(0, argument)
```
**c++**: 
```cpp
signature->erase(0, argument)
```

## Swap:
Swaps two chars of the signature (first char with char at arguments position)

**js**: 
```javascript
var c=signature[0]; 
signature[0]=signature[argument%signature.length]; 
signature[argument%signature.length]=c;
```
**c++**: 
```cpp
char c = signature[0];
signature[0] = signature[argument % signature->length()];
signature[argument] = c;
```