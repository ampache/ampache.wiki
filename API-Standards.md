# API Standards

Here I will be documenting standards that all Ampache API's should follow.

There will be inconsistencies between the current API's and we will be working on merging to a clear set of standards.

## Rules regarding objects and data

For now I've just written down a few rules that i will be following:

* ID is a string for all objects.
* Everything that has an ID should include this in the response.
* All other integers are cast to int
* Same thing for doubles
* Null values are to be cast as empty strings or zero
* Total count is depreciated but not to be removed until API 5.
* Genre in songs is depreciated and will be removed in API 5.
* Python3-ampache will produce example files for all methods exactly as received to help identify methods that don't enforce these rules.