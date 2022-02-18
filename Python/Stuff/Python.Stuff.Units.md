Simple number formatters. 
<br>


<table><caption><h5>ExponentNotation</h5></caption>
<tr><th scope="col">Sample</th><th scope="col">Output</th></tr>
<tr><td>

```python
n = ExponentNotation(43**21)
n.notation = ExponentNotation.Scientific
print(f"ExponentNotation(Scientific): {str(n).lower()}")
n.notation = ExponentNotation.Engineering
print(f"ExponentNotation(Engineering): {str(n).lower()}")
```
</td><td>

```
ExponentNotation(Scientific): 2.008e34
ExponentNotation(Engineering): 20.083e33
```
\* P.S. I prefer Engineering notation


</td></tr>
</table>

<table><caption><h5>ReadableSize</h5></caption>
<tr><th scope="col">Sample</th><th scope="col">Output</th></tr>
<tr><td>

```python
n = ReadableSize(1<<24)
n.format = ReadableSize.IEC
print(f"ReadableSize(IEC): {n}B")
n.format = ReadableSize.SI
print(f"ReadableSize(SI): {n}B")
```
</td><td>

```
ReadableSize(IEC): 16.00 MiB
ReadableSize(SI): 16.78 MB
```
Note that "actual" unit is  manually appended.  
Could be [b]its, [B]ytes, [m]eters, [M]iles etc...

</td></tr>
</table>
