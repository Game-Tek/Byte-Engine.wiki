# FVector
Game Studio's implementation of the vector class.

## Class Contents
### Variables
#### Private

`size_t Length`\
The array's length.

`size_t Capacity`\
The array's allocated capacity.

`T * Data`\
Pointer to the array's data/buffer.

### Methods
#### Public

Constructs a new FVector and allocates some previsional space.\
`FVector()`

Constructs a new FVector allocating space for the quantity of elements specified in length.\
`explicit FVector(const size_t length)`

Constructs a new FVector filling the internal array with the contents of the passed in array.\
`FVector(T Array[], const size_t length)`

Constructs a new FVector from another FVector.\
`FVector(const FVector & Other)`

Assigns the internal array the contents of the passed in array.\
`FVector & operator=(T Other[])`

Assigns this object the data of the passed in FVector.\
`FVector & operator=(const FVector & Other)`

Places the passed in element at the end of the array.\
`void push_back(const T & obj)`

Places the passed in array at the end of the array.\
`void push_back(T arr[], size_t length)`

Deletes the array's last element.\
`void pop_back()`

Places the passed in element at the specified index and shifts the rest of the array forward to fit it in.\
`void insert(size_t index, const T & obj)`

Places the passed array at the specified index and shifts the rest of the array forward to fit it in.\
`void insert(const size_t index, T arr[], const size_t length)`

Overwrites existing data with the data from the passed array.\
`void overlay(const size_t index, T arr[], const size_t length)`

Adjusts the array's size to only fit the passed array.\
`void recreate(T arr[], const size_t length)`

Deletes the element at the specified index and shifts the array backwards to fill the empty space.\
`void erase(const size_t index)`

Deletes all elements between index and index + length and shifts the entiry array backwards to fill the empty space.\
`void erase(const size_t index, const size_t length)`

Looks for object inside of the array and when it finds it, it deletes it.\
`void eraseObject(T & object)`

Returns the element at the specified index. ONLY CHECKS FOR OUT OF BOUNDS IN DEBUG BUILDS.\
`T & operator[](const size_t index)`

Returns the element at the specified index. ONLY CHECKS FOR OUT OF BOUNDS IN DEBUG BUILDS.\
`const T & operator[](const size_t index) const`

Retuns the ocuppied elements count.\
`size_t length() const`

Returns a pointer to the allocated array.\
`T * data()`

#### Private
Allocates a new a array of type T with enough space to hold elementcount elements.\
`T * allocate(const size_t elementcount)`

Fills array to with from.\
`void copyarray(T * from, T * to)`

Allocates a new array if Length + newelements exceeds the allocated space.\
`void checkfornew(const size_t additionalelements)`