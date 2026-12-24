# Lab 9 notes
 

Task 1: Arrays
1. What does unset() leave behind in the keys of an indexed array?

unset() removes an element but does not renumber the remaining keys. The original key numbers stay the same.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?

array_filter() keeps the original keys of the matching elements. We use array_values() to reset the keys and get a fresh list starting from 0.

3. What is the PHP equivalent of JavaScript's map, filter and reduce?

array_map() is used to change each element.

array_filter() is used to select elements that match a condition.

array_reduce() is used to combine all elements into one value.

4. What does usort need as its second argument, and what does <=> return?

usort() needs a comparison function as its second argument to decide the sorting order. The <=> operator returns:

-1 if the left value is smaller.

0 if both values are equal.

1 if the left value is greater.

5. Why is an array of records the same shape as JSON?

Because both store a list of records containing key-value pairs. In PHP, each record is an associative array, while JSON stores each record as an object. This makes it easy to convert JSON into PHP arrays using json_decode().