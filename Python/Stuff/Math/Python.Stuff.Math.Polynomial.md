Multivariate Polynomial

<table><caption><h5>Polynomial</h5></caption>
<tr><th scope="col">Sample</th><th scope="col">Output</th></tr>
<tr><td>

```python
a = Polynomial({
    Polynomial.VariablesExponents({ "x":1 }):1,
    Polynomial.VariablesExponents({ "y":1 }):1,
})
b = Polynomial({
    Polynomial.VariablesExponents({ "x":1 }):1,
    Polynomial.VariablesExponents({ "y":1 }):-1,
})
print(f"a=[{a}], b=[{b}]")
print(f"================================")
print(f"Addition        : [{a+b}]")
print(f"Subtraction     : [{a-b}]")
print(f"Multiplication  : [{a*b}]")
```
</td><td>

Supports simple operations : <br/>
Addition, Subtraction and Multiplication <br/>

```
a=[x +y], b=[x -y]
================================
Addition        : [2x]
Subtraction     : [2y]
Multiplication  : [x² -y²]
``` 
</td></tr>
<tr><td>

```python
a = Polynomial({
    Polynomial.VariablesExponents({ "x":3 }):2,
    Polynomial.VariablesExponents({ "x":2, "y":1 }):12,
    Polynomial.VariablesExponents({ "x":1, "y":2 }):15,
    Polynomial.VariablesExponents({ "y":3 }):-9,
})
b = Polynomial({
    Polynomial.VariablesExponents({ "x":1 }):1,
    Polynomial.VariablesExponents({ "y":1 }):3,
})
q, r = a/b
print(f"a=[{a}], b=[{b}], a/b=[{q}, {r}]")
```
</td><td>

Even (partially) supports division

```
a=[2x³ +12x²y +15xy² -9y³], b=[x +3y], a/b=[2x² +6xy -3y², 0]
``` 
</td></tr>
<tr><td>

```python
a = Polynomial({
    Polynomial.VariablesExponents({ "x":2 }):1,
    Polynomial.VariablesExponents({ "y":2 }):-1,
})
b = Polynomial({
    Polynomial.VariablesExponents({ "x":1 }):1,
})
c = Polynomial({
    Polynomial.VariablesExponents({ "y":1 }):1,
})
qb, rb, qc, rc = (*(a/b) , *(a/c))
print(f"a/b=[{qb}, {rb}], a/c=[{qc}, {rc}]")
```
</td><td>

\* Fails due to lexical ordering of variable(s)<br>
** c is a "y" term but a's first (largest) term only contains an "x"
```
a/b=[x, -y²], a/c=[x²y⁻¹ -y, 0]
``` 
</td></tr>


</td></tr>
</table>
