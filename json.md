# Tools
[jsonpath online evaluator](https://jsonpath.com/)
  
# kubectl
{"\n"}  <-- newline<br>
{"\t"}  <-- tab

```
kubectl get nodes -o=jsonpath='{.items[*].metadata.name}{"\n"}{.items[*].status.capacity.cpu}'

master node01
4      4
```

## Sort
```
kubectl get nodes --sort-by=.metadata.name

NAME         STATUS   ROLES           AGE     VERSION
kubemaster   Ready    control-plane   2d20h   v1.27.3
kubenode01   Ready    <none>          45h     v1.27.3
kubenode02   Ready    <none>          45h     v1.27.3
```

## Custom Columns
```
kubectl get node -o=custom-columns=<COLUMN NAME>:<JSON PATH>
```
custom-column json path excludes the array name, as custom-column assumes it is for every item in the array.

Example:
```
kubectl get nodes -o=custom-columns=NODE:.metadata.name,CPU:.status.capacity.cpu

NODE    CPU
master   4
node01   4
```

## Loops - Range

This is the desired result.
```
for each node
  print node name \t print cpu count \n
end for
```
{range <range specifier}{.attributex}{other attributes and formatting}{end}<br>

example:
```
kubectl get nodes -o=jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.capacity.cpu}{"\n"}{end}'

master    4
node01    4
```

# Query Basics
[json path](https://github.com/json-path/JsonPath)

> $ - root element<br>
> [] - array<br>
> {} - dictionary<br>
> * - wildcard<br>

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

$[0:3]<br>   <-- NOTE: does not include element "3". It reads from element 0 up to, but not including element 3. 
result: <br>
```
[
12,
43,
23
]
```

$[-1:0]   <-- Get the last element
$[-3:]    <-- The last three elements

$.*.color   <-- returns a list of the color attribute of every element in the dictionary
$[*].color <-- returns the color attribute of every element in the array

Other comparisons<br>
@ == 40 <br>
@ != 40 <br>
@ in [40, 56] <br>
@ nin [40, 56] <br>