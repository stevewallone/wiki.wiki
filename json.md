# Query
[json path](https://github.com/json-path/JsonPath)

$ - root element<br>
[] - array<br>
{} - dictionary<br>
* - wildcard<br>

example.json (array)
```
[
12,
43,
23,
56
]
```

Query for elements > 40

?() - query delimiters <br>
@ - each element in the list <br>

$[?( @ > 40 )] <br>
result: <br>
```
[
43,
56
]
```

$[0,3]<br>
result: <br>
```
[
12,
23
]
```

$.*.color   <-- returns a list of the color attribute of every element in the dictionary
$[*].color <-- returns the color attribute of every element in the array

Other comparisons<br>
@ == 40 <br>
@ != 40 <br>
@ in [40, 56] <br>
@ nin [40, 56] <br>