Credits to [https://cryptobook.nakov.com/asymmetric-key-ciphers/elliptic-curve-cryptography-ecc](https://cryptobook.nakov.com/asymmetric-key-ciphers/elliptic-curve-cryptography-ecc) for simplified Weierstrass example/results.  
Curves inherit the `EllipticCurve` abstract class and only need to implement specific methods. Namely the `Dot` product method and the `DecompressPoint`.  
Test/Samples below are mainly to show/check the cyclic properties of `EllipticCurve`(s) when doing `Point` addition/multiplication.  
<br>

⚠️ Since `Point` addition/multiplication only differs by slope, the slopes in these examples are calculated _seperately_ before the `Point` coordinates.  
\* It seems to works here. But `Modulo` and `PowerModulo` have been used on the slope itself.  
\** I don't know if it will affect the curve (esp `Modulo`)😅  

<table><caption><h5>Weierstrass</h5></caption>
<tr><th scope="col">Sample</th><td>

```python
with Weierstrass(17, 0, 7, EllipticCurve.Point(15, 13), Order=18) as curve : 
    actual = curve.G
    for _ in range(100 - 1) : actual += curve.G
    print(f"[{curve}] => expected:{curve.G*100}, actual:{actual}, compression:{curve.DecompressPoint(curve.CompressPoint(curve.G))}")
```
</td></tr>
<tr><th scope="col">Output</th><td>

```
[Weierstrass(Prime=17, A=0, B=7, G=Point(x=15, y=13), Order=18, Cofactor=None)] => expected:Point(x=1, y=5), actual:Point(x=1, y=5), compression:Point(x=15, y=13)
``` 
</td></tr>
</table>

<table><caption><h5>Montgomery</h5></caption>
<tr><th scope="col">Sample</th><td>

```python
with Montgomery(11, 5, 7) as curve : 
    points = curve.GeneratePoints()
    curve.Order = len(points)

    n = 0
    for point in points : 
        if point==EllipticCurve.Point.O : continue
        m = len(set([i*point for i in range(curve.Order)]))
        if m>n : 
            n = m
            curve.G = point
        if curve.Order==m : break

    actual = curve.G
    for _ in range(100 - 1) : actual += curve.G
    print(f"[{curve}] => expected:{curve.G*100}, actual:{actual}, compression:{curve.DecompressPoint(curve.CompressPoint(curve.G))}")   
```
</td></tr>
<tr><th scope="col">Output</th><td>

Additional segment to choose a/the generator `Point` `G` with the largest n/`Order`
```
[Montgomery(Prime=11, A=5, B=7, G=Point(x=5, y=4), Order=12, Cofactor=None)] => expected:Point(x=2, y=8), actual:Point(x=2, y=8), compression:Point(x=5, y=4)
``` 
</td></tr>
</table>

<table><caption><h5>TwistedEdwards</h5></caption>
<tr><th scope="col">Sample</th><td>

```python
with TwistedEdwards(13, 10, 6) as curve :
    points = curve.GeneratePoints()
    curve.Order = len(points)

    n = 0
    for point in points : 
        if point==EllipticCurve.Point.O : continue
        m = len(set([i*point for i in range(curve.Order)]))
        if m>n : 
            n = m
            curve.G = point
        if curve.Order==m : break

    actual = curve.G
    for _ in range(100 - 1) : actual += curve.G
    print(f"[{curve}] => expected:{curve.G*100}, actual:{actual}, compression:{curve.DecompressPoint(curve.CompressPoint(curve.G))}")    
```
</td></tr>
<tr><th scope="col">Output</th><td>

Additional segment to choose a/the generator `Point` `G` with the largest n/`Order`
```
[TwistedEdwards(Prime=13, A=10, B=6, G=Point(x=7, y=4), Order=17, Cofactor=None)] => expected:Point(x=2, y=0), actual:Point(x=2, y=0), compression:Point(x=7, y=4)
``` 
</td></tr>
</table>
