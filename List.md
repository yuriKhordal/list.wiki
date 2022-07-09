A list data structure.  
To generate a list, use the `STRUCT_LIST` macro at the start of the program.

# Table of Contents
- [Structure](#Structure)
- ["Constructors"](#Constructors)
  - [ListName_new](#ListName_new)
  - [ListName_news](#ListName_news)
  - [ListName_newa](#ListName_newa)
  - [ListName_init](#ListName_init)
- [Properties](#Properties)
  - [Size](#Size)
  - [Max Size](#Max-Size)
  - [Array Pointer](#Array-Pointer)
- [Get/Set](#GetSet)
  - [Get](#Get)
  - [At](#At)
  - [Set](#Set)
- [Add/Remove/Insert](#AddRemoveInsert)
  - [Add](#Add)
  - [Add Array](#Add-Array)
  - [Remove](#Remove)
  - [Remove Last](#Remove-Last)
  - [Insert](#Insert)
  - [Insert Array](#Insert-Array)
- [Misc](#Misc)
  - [Enlarge](#Enlarge)
  - [To Array](#To-Array)
  - [To New Array](#To-New-Array)
  - [Delete](#Delete)

# Structure
```c
typedef struct ListName{
  type* _arr;
  size_t _size;
  size_t _maxSize;
} ListName;
```

# "Constructors"
Not really constructors per se, as C doesn't work like that, but the following functions create and initialize a new list and return a pointer to it, so kinda like constructors.

## ListName_new
Create a new list with the default size(See 'DEFAULT_SIZE').
```c
ListName* ListName_new()
```
- Returns: A new(malloc'd) list.

## ListName_news
Create a new list with a given size.
The list may be of bigger size, but never smaller.
```c
ListName* ListName_news(size_t size)
```
- `size`: The initial size of the list.
- Returns: A new(malloc'd) list.

## ListName_newa
Create a new list from an array.
The list may be of bigger size, but never smaller.
```c
ListName* ListName_newa(const type* arr, size_t size)
```
- `arr`: A pointer to an array to initialize the list with.
- `size`: The size of the array, or how many elements to copy.
- Returns: A new(malloc'd) list initialized to a copy of `arr`.

## ListName_init
Mostly an internal method, Initializes a list.  
Will not free memory! If the list is already initialized, free before calling!
```c
void ListName_init(ListName* list, size_t size)
```
- `list`: The pointer to the list.
- `size`: The initial size of the list.

# Properties
## Size
Returns the amount of elements in the array.
```c
size_t ListName_size(ListName* list)
```
- `list`: The pointer to the list.
- Returns: The size of the array.

## Max Size
Returns the size of the array, the maximum amount of elements the list can store before resizing.
```c
size_t ListName_maxSize(ListName* list)
```
- `list`: The pointer to the list.
- Returns: The maximum size of the array.

## Array Pointer
Returns the internal array pointer of a list.
```c
size_t ListName_getArrayPtr(ListName* list)
```
- `list`: The pointer to the list.
- Returns: The pointer to the list.

# Get/Set
## Get
Returns an element at a given index.
```c
type ListName_get(const List_name* list, size_t index)
```
- `list`: The pointer to the list.
- `index`: The index of the element to return.
- Returns: A pointer to the element at `index`.

## At
Returns a pointer to an element at a given index.
```c
type* ListName_at(List_name* list, size_t index)
```
- `list`: The pointer to the list.
- `index`: The index of the element to return.
- Returns: The element at `index`.

## Set
Sets an element at a given index.
```c
void ListName_set(List_name* list, type element, size_t index)
```
- `list`: The pointer to the list.
- `element`: The element to place at `index`.
- `index`: The index of the element to set.
- Returns: The element at `index`.

# Add/Remove/Insert
## Add
Adds an element to the end of the list.
```c
void ListName_add(List_name* list, type element)
```
- `list`: The pointer to the list.
- `element`: The element to add to the list.

## Add Array
Copies an array to the end of the list.
```c
void ListName_addArray(List_name* list, const type* arr, size_t size)
```
- `list`: The pointer to the list.
- `arr`: The array to copy to the end of the list.
- `size`: The size of the array, or the number of elements to copy.

## Remove
Removes an element at a given index.
```c
void ListName_remove(List_name* list, size_t index)
```
- `list`: The pointer to the list.
- `index`: The index of the element to remove.

## Remove Last
Removes the last element from the list.
```c
void ListName_remove_last(List_name* list)
```
- `list`: The pointer to the list.

## Insert
Inserts an element to a given index in the list.
```c
void ListName_insert(List_name* list, type element, size_t index)
```
- `list`: The pointer to the list.
- `element`: The element to insert into the list.
- `index`: The index of the element to insert.

## Insert Array
Copies an array to a given index in the list.
```c
void ListName_insertArray(List_name* list, const type* arr, size_t size, size_t index)
```
- `list`: The pointer to the list.
- `arr`: The array to copy to the list.
- `size`: The size of the array, or the number of elements to copy.
- `index`: The index at which to copy the array to.

# Misc
## Enlarge
Enlarge the maximum size of the list if it's full enough.
This implementation doubles the list's size if the list is more than half-full.
```c
void ListName_enlarge(List_name* list)
```
- `list`: The pointer to the list.

## To Array
Copies contents of the list into an array.
```c
type* ListName_toArray(const List_name* list, type* arr, size_t size)
```
- `list`: The pointer to the list.
- `arr`: A pointer to an array to copy the list into.
- `size`: The size of the array, or the number of elements to copy.
- Returns: The array `arr`.

## To New Array
Copies contents of the list into a new array.
```c
type* ListName_toNewArray(const List_name* list)
```
- `list`: The pointer to the list.
- Returns: A new allocated array, with the same size as the list.

## Delete
Free all the memory used by the list.
Do not call with lists that aren't malloc'd! Call `free(list->_arr)` instead.
```c
void ListName_delete(List_name* list)
```
- `list`: The pointer to the list.