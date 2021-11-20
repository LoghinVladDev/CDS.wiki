## Basic Syntax

To use CDS objects, remember that all objects & types are inclosed into cds namespace

Example

```cpp
#include <CDS/Array>
#include <iostream>

int main () {
    cds :: Array < int > arr = { 1, 2, 3 };

    std :: cout << arr << '\n'; /// will print [ 1, 2, 3 ]
    return 0; 
}
```

```cpp
#include <CDS/Array>
#include <iostream>

using namespace cds;

int main () {
    Array < int > arr = { 1, 2, 3 };

    std :: cout << arr << '\n'; /// will print [ 1, 2, 3 ]
    return 0; 
}
```

If familliar with C++ STL / Java, most classes should be intuitive to use
### Feature Examples

#### String Formatting
```cpp
// #include <CDS/String>
std :: cout << cds :: String :: f ( "%s has %d %s", "Mary", 4, "apples" );
```
#### Sequences for functional programming
```cpp
// #include <CDS/Array>
// #include <CDS/Integer>
// #include <CDS/Sequence>
std :: cout << cds :: Array < int > { 1, 2, 3, 4 }.sequence().filter( cds :: Int :: isEven ).toArray() << '\n'; /// prints [ 2, 4 ] 
```
#### Threading examples
```cpp

///#include <CDS/Thread>
int x = 5;
auto thread = cds :: Runnable ([& x]{
    for ( int i = 0; i < 10; ++ i ) 
         ++ x;
});

thread.start();
thread.join();

///#include <CDS/Async>
///#include <CDS/String>
auto asyncFunction = cds :: Async ([]( cds :: String const & str ){
   /// some heavy string processing
   return 3;
});

auto returnValue = asyncFunction ("Test String");

/// other operations

std :: cout << returnValue.get() << '\n';

```

#### Platform Utilities
```cpp

/**
   program is run into /home/loghin/work
*/

///#include <CDS/Path>
cds :: Path p;
std :: cout << p.parent() << '\n'; /// prints /home/loghin

for ( auto & entry : p.walk () ) {
   std :: cout << entry.files () << '\n'; /// prints files in /home/loghin/work and in contained subdirectories
}

for ( auto & entry : p.walk (1) ) {
   std :: cout << entry.directories() << '\n'; /// prints directories ONLY in /home/loghin/work
} 

```