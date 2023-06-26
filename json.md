# Query
[json path](https://github.com/json-path/JsonPath)

$ - root element<br>
[] - array<br>
{} - dictionary<br>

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

Other comparisons<br>
@ == 40 <br>
@ != 40 <br>
@ in [40, 56] <br>
@ nin [40, 56] <br>