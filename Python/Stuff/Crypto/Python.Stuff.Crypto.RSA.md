RSA en/de-cryption is "cyclic".  
Thus it suffices to simply foward calls with the relevant key.
```python
def EnCrypt(self, p) : return self.Crypt(m=p, key=self.Exponent)
def DeCrypt(self, c) : return self.Crypt(m=c, key=self.D)
def Crypt(self, m, key) : return m**key % self.Modulus
```
<br/>

<table><caption><h5>RSA(13, 7, 5)</h5></caption>
<tr><th scope="col">Sample</th><th scope="col">Output</th></tr>
<tr><td>

```python
with RSA(13, 7, 5) as rsa : 
    message = b"HELLO WORLD"

    message = bytearray([rsa.EnCrypt(m) for m in message])
    print(message)

    message = bytearray([rsa.DeCrypt(m) for m in message])
    print(message)
```
</td><td>

```
bytearray(b'\x0b>\x14\x145\x02D5\n\x14W')
bytearray(b'HELLO WORLD')
``` 

Modulus = 13 * 7 = 91 <br/>
Each byte can en/de-crypt directly. <br/>
But must be uppercase. (`Z` is 90)
</td></tr>
</table>

<table><caption><h5>RSA(61, 53, 17)</h5></caption>
<tr><th scope="col">Sample</th><th scope="col">Output</th></tr>
<tr><td>

```python
with RSA(61, 53, 17) as rsa : 
    bitz = int(log2(rsa.Modulus))
    bytez = -(bitz // -8)
    message = b"Hello World!"

    message = "{0:0b}".format(int.from_bytes(message, "big")) ; message = message.zfill(-(len(message)//-bitz)*bitz)
    message = [int(message[i:i+bitz], 2) for i in range(0, len(message), bitz)]
    message = [rsa.EnCrypt(m) for m in message]
    message = b"".join([m.to_bytes(bytez, "big") for m in message])
    print(message)

    message = [int.from_bytes(message[i:i+bytez], "big") for i in range(0, len(message), bytez)]
    message = [rsa.DeCrypt(m) for m in message]
    message = "".join(["{0:0>{1}b}".format(m, bitz) for m in message])
    message = int(message, 2).to_bytes(-(len(message)// -8), "big").strip(b"\x00")
    print(message)
```
</td><td>

```
b'\x0b\xb8\t\xa2\x05-\x00\xf8\x04_\x08\x85\x08P\x06\xe2\x02\x84'
b'Hello World!'
``` 

Modulus = 61 * 53 = 3233 (11-bits rounded down) <br/>
\* `bytez` has "upsidedown" flooring applied (ceil).<br/><br/>
**_Encrypt_**: <br/>
Data needs to be split into blocks of 11-bits but each output block will be 2-bytes (16-bits)<br/>

**_Decrypt_**: <br/>
Data will be sliced every 2-bytes (16-bits) and reassembeled in blocks of 11-bits.<br/>
However conversion back to the plaintext *may* result in padding which needs to be removed.<br/>
</td></tr>
</table>
