Pseudo Random Number Generator.  
Has "perfect" distibution (see [this section](#range-of-bitprngx--2%E2%81%BF))
<br>


<table><caption><h5>BitPrng(1->100).Next(0)</h5></caption>
<tr><th scope="col">Sample/Test</th><th scope="col">Output</th></tr>
<tr><td>

Aside from the PRNGs with only 1 & 2 bits... 
The outputs of the PRNGs are different with the same input `0` (see float equivalent)

```python
for bitz in range(1, 101) : 
    prng = BitPrng(bitz)
    v = prng.Next(0)
    inHex = f"{v:x}"
    inHex = f"{inHex[:5]}...{inHex[-5:]}" if len(inHex)>13 else f"{inHex: >13}"
    print(f"[BitPrng({bitz: >3})] => hex:" + f"[{inHex}]" + f", float:[{v/prng.mask:.3f}]\n")
```
</td><td>

```
[BitPrng(  1)] => hex:[            1], float:[1.000]
[BitPrng(  2)] => hex:[            3], float:[1.000]
[BitPrng(  3)] => hex:[            3], float:[0.429]
[BitPrng(  4)] => hex:[            d], float:[0.867]
[BitPrng(  5)] => hex:[            1], float:[0.032]
[BitPrng(  6)] => hex:[           11], float:[0.270]
[BitPrng(  7)] => hex:[           31], float:[0.386]
[BitPrng(  8)] => hex:[           e9], float:[0.914]
[BitPrng(  9)] => hex:[           a9], float:[0.331]
[BitPrng( 10)] => hex:[           89], float:[0.134]
[BitPrng( 11)] => hex:[          709], float:[0.880]
[BitPrng( 12)] => hex:[          3c9], float:[0.237]
[BitPrng( 13)] => hex:[          dc9], float:[0.431]
[BitPrng( 14)] => hex:[          449], float:[0.067]
[BitPrng( 15)] => hex:[         6c49], float:[0.846]
[BitPrng( 16)] => hex:[         539b], float:[0.327]
[BitPrng( 17)] => hex:[         839b], float:[0.257]
[BitPrng( 18)] => hex:[        3ad9b], float:[0.920]
[BitPrng( 19)] => hex:[        76d9b], float:[0.929]
[BitPrng( 20)] => hex:[        9999b], float:[0.600]
[BitPrng( 21)] => hex:[       1c999b], float:[0.894]
[BitPrng( 22)] => hex:[        5319b], float:[0.081]
[BitPrng( 23)] => hex:[       69319b], float:[0.822]
[BitPrng( 24)] => hex:[       d3419b], float:[0.825]
[BitPrng( 25)] => hex:[      1c3419b], float:[0.881]
[BitPrng( 26)] => hex:[      36ba19b], float:[0.855]
[BitPrng( 27)] => hex:[      22ba19b], float:[0.271]
[BitPrng( 28)] => hex:[      96a619b], float:[0.588]
[BitPrng( 29)] => hex:[      e6a619b], float:[0.450]
[BitPrng( 30)] => hex:[      512e19b], float:[0.079]
[BitPrng( 31)] => hex:[     3112e19b], float:[0.383]
[BitPrng( 32)] => hex:[     f8a2637b], float:[0.971]
[BitPrng( 33)] => hex:[    1a0a2637b], float:[0.814]
[BitPrng( 34)] => hex:[    2a19c637b], float:[0.658]
[BitPrng( 35)] => hex:[    2019c637b], float:[0.251]
[BitPrng( 36)] => hex:[    950a0637b], float:[0.582]
[BitPrng( 37)] => hex:[    2d0a0637b], float:[0.088]
[BitPrng( 38)] => hex:[    1cd98637b], float:[0.028]
[BitPrng( 39)] => hex:[   23cd98637b], float:[0.280]
[BitPrng( 40)] => hex:[    665a8637b], float:[0.025]
[BitPrng( 41)] => hex:[   1e65a8637b], float:[0.059]
[BitPrng( 42)] => hex:[  34088c8637b], float:[0.813]
[BitPrng( 43)] => hex:[  5a088c8637b], float:[0.703]
[BitPrng( 44)] => hex:[  98bbe08637b], float:[0.597]
[BitPrng( 45)] => hex:[ 130bbe08637b], float:[0.595]
[BitPrng( 46)] => hex:[  dc37488637b], float:[0.215]
[BitPrng( 47)] => hex:[ 4bc37488637b], float:[0.592]
[BitPrng( 48)] => hex:[ 16438588637b], float:[0.087]
[BitPrng( 49)] => hex:[13e438588637b], float:[0.622]
[BitPrng( 50)] => hex:[293140f88637b], float:[0.644]
[BitPrng( 51)] => hex:[773140f88637b], float:[0.931]
[BitPrng( 52)] => hex:[3caaecb88637b], float:[0.237]
[BitPrng( 53)] => hex:[1d4aa...8637b], float:[0.915]
[BitPrng( 54)] => hex:[36914...8637b], float:[0.853]
[BitPrng( 55)] => hex:[34914...8637b], float:[0.411]
[BitPrng( 56)] => hex:[266a6...8637b], float:[0.150]
[BitPrng( 57)] => hex:[7e6a6...8637b], float:[0.247]
[BitPrng( 58)] => hex:[2f1cb...8637b], float:[0.736]
[BitPrng( 59)] => hex:[291cb...8637b], float:[0.321]
[BitPrng( 60)] => hex:[87946...8637b], float:[0.530]
[BitPrng( 61)] => hex:[3f946...8637b], float:[0.124]
[BitPrng( 62)] => hex:[9a0f8...8637b], float:[0.150]
[BitPrng( 63)] => hex:[4fa0f...8637b], float:[0.622]
[BitPrng( 64)] => hex:[1a6cd...d9855], float:[0.103]
[BitPrng( 65)] => hex:[566cd...d9855], float:[0.169]
[BitPrng( 66)] => hex:[9148f...d9855], float:[0.142]
[BitPrng( 67)] => hex:[6c148...d9855], float:[0.844]
[BitPrng( 68)] => hex:[bdb5f...d9855], float:[0.741]
[BitPrng( 69)] => hex:[1f9b5...d9855], float:[0.988]
[BitPrng( 70)] => hex:[359f4...d9855], float:[0.838]
[BitPrng( 71)] => hex:[2a9f4...d9855], float:[0.333]
[BitPrng( 72)] => hex:[8f9bd...d9855], float:[0.561]
[BitPrng( 73)] => hex:[1fb9b...d9855], float:[0.991]
[BitPrng( 74)] => hex:[3f59e...d9855], float:[0.062]
[BitPrng( 75)] => hex:[16f59...d9855], float:[0.179]
[BitPrng( 76)] => hex:[42e4a...d9855], float:[0.261]
[BitPrng( 77)] => hex:[3ee4a...d9855], float:[0.123]
[BitPrng( 78)] => hex:[3335c...d9855], float:[0.800]
[BitPrng( 79)] => hex:[7035c...d9855], float:[0.877]
[BitPrng( 80)] => hex:[95b5f...d9855], float:[0.585]
[BitPrng( 81)] => hex:[69b5f...d9855], float:[0.206]
[BitPrng( 82)] => hex:[1f7ba...d9855], float:[0.492]
[BitPrng( 83)] => hex:[227ba...d9855], float:[0.269]
[BitPrng( 84)] => hex:[51fd9...d9855], float:[0.320]
[BitPrng( 85)] => hex:[55fd9...d9855], float:[0.168]
[BitPrng( 86)] => hex:[a810f...d9855], float:[0.164]
[BitPrng( 87)] => hex:[69810...d9855], float:[0.824]
[BitPrng( 88)] => hex:[3e91a...d9855], float:[0.244]
[BitPrng( 89)] => hex:[1da91...d9855], float:[0.927]
[BitPrng( 90)] => hex:[363ed...d9855], float:[0.848]
[BitPrng( 91)] => hex:[7f3ed...d9855], float:[0.994]
[BitPrng( 92)] => hex:[456e4...d9855], float:[0.271]
[BitPrng( 93)] => hex:[516e4...d9855], float:[0.159]
[BitPrng( 94)] => hex:[349ee...d9855], float:[0.822]
[BitPrng( 95)] => hex:[b9eea...d9855], float:[0.091]
[BitPrng( 96)] => hex:[c366f...d9855], float:[0.763]
[BitPrng( 97)] => hex:[1cf66...d9855], float:[0.905]
[BitPrng( 98)] => hex:[10d1b...d9855], float:[0.263]
[BitPrng( 99)] => hex:[7fd1b...d9855], float:[0.999]
[BitPrng(100)] => hex:[da3f3...d9855], float:[0.853]
```
</td></tr>
</table>

<table><caption><h5>BitPrng().Next(0->9)</h5></caption>
<tr><th scope="col">Sample/Test</th><th scope="col">Output</th></tr>
<tr><td>

Outputs of sequential inputs "do not follow a pattern" (see float equivalent);  
Even for neighbouring PRNGs sizes `1023`, `1024`, `1025`
```python
for bitz in [256, 512, 1023, 1024, 1025] : 
    prng = BitPrng(bitz)
    print("================")
    print(f"BitPrng({bitz}).Next(0->9)")
    print("================")
    for i in range(10) : 
        v = prng.Next(i)
        inHex = f"{v:x}"
        inHex = f"{inHex[:5]}...{inHex[-5:]}" if len(inHex)>13 else f"{inHex: >13}"
        print("hex:" + f"[{inHex}]" + f", float:[{v/prng.mask:.3f}]")
    print("================\n")
```
</td><td>

```
================
BitPrng(256).Next(0->9)
================
hex:[bf54f...cd0b7], float:[0.747]
hex:[78769...148fc], float:[0.471]
hex:[1fc6b...61159], float:[0.124]
hex:[567bc...c7866], float:[0.338]
hex:[32503...50f03], float:[0.197]
hex:[81f13...41f48], float:[0.508]
hex:[a1f6a...02fa5], float:[0.633]
hex:[6e41d...e22b2], float:[0.431]
hex:[bcbab...54d4f], float:[0.737]
hex:[2d7e4...21194], float:[0.178]
================

================
BitPrng(512).Next(0->9)
================
hex:[ee2ec...d7ab7], float:[0.930]
hex:[5e42e...44afc], float:[0.368]
hex:[d0d5b...d3f59], float:[0.816]
hex:[a8123...e2666], float:[0.657]
hex:[1c5f9...2cd03], float:[0.111]
hex:[213a5...80d48], float:[0.130]
hex:[ddf3f...959a5], float:[0.867]
hex:[c3f4f...f18b2], float:[0.765]
hex:[aa489...2974f], float:[0.665]
hex:[60418...e8f94], float:[0.376]
================

================
BitPrng(1023).Next(0->9)
================
hex:[8d3b2...d7ab7], float:[0.069]
hex:[77812...44afc], float:[0.934]
hex:[16857...d3f59], float:[0.176]
hex:[2fb5b...e2666], float:[0.373]
hex:[29f3a...2cd03], float:[0.328]
hex:[23347...80d48], float:[0.275]
hex:[c2876...959a5], float:[0.095]
hex:[2c2f8...f18b2], float:[0.345]
hex:[48867...2974f], float:[0.035]
hex:[30465...e8f94], float:[0.377]
================

================
BitPrng(1024).Next(0->9)
================
hex:[853ea...c05b1], float:[0.033]
hex:[6d2ec...24826], float:[0.426]
hex:[baeaa...30d5b], float:[0.730]
hex:[47742...7b8d0], float:[0.279]
hex:[62e78...4d85d], float:[0.386]
hex:[fbe79...17ad2], float:[0.984]
hex:[90ab4...1d007], float:[0.565]
hex:[edf2e...53b7c], float:[0.929]
hex:[5240a...ecb09], float:[0.321]
hex:[39f4c...b2d7e], float:[0.226]
================

================
BitPrng(1025).Next(0->9)
================
hex:[1d813...c05b1], float:[0.922]
hex:[16bee...24826], float:[0.711]
hex:[2c2aa...30d5b], float:[0.086]
hex:[12034...7b8d0], float:[0.563]
hex:[17e27...4d85d], float:[0.746]
hex:[16427...17ad2], float:[0.696]
hex:[45eb4...1d007], float:[0.137]
hex:[11332...53b7c], float:[0.537]
hex:[1a400...ecb09], float:[0.820]
hex:[5534c...b2d7e], float:[0.166]
================
```

</td></tr>
</table>

<table><caption><h5>BitPrng().Next() x10</h5></caption>
<tr><th scope="col">Sample/Test</th><th scope="col">Output</th></tr>
<tr><td>

Outputs of chained inputs _also_ "do not follow a pattern" (see float equivalent);  
Even for neighbouring PRNGs sizes `1023`, `1024`, `1025`
```python
for bitz in [256, 512, 1023, 1024, 1025] : 
    prng = BitPrng(bitz)
    print("================")
    print(f"BitPrng({bitz}).Next() x10")
    print("================")
    v = 0
    for _ in range(10) : 
        v = prng.Next(v)
        inHex = f"{v:x}"
        inHex = f"{inHex[:5]}...{inHex[-5:]}" if len(inHex)>13 else f"{inHex: >13}"
        print("hex:" + f"[{inHex}]" + f", float:[{v/prng.mask:.3f}]")
    print("================\n")
```
</td><td>

```
================
BitPrng(256).Next() x10
================
hex:[bf54f...cd0b7], float:[0.747]
hex:[a715a...a43c2], float:[0.653]
hex:[b2b2a...7f499], float:[0.698]
hex:[57e24...21c44], float:[0.343]
hex:[7198d...f4fc3], float:[0.444]
hex:[30e81...60fa6], float:[0.191]
hex:[ce5b7...f0485], float:[0.806]
hex:[f5dc6...d1cc8], float:[0.960]
hex:[1877f...be38f], float:[0.096]
hex:[3666a...f6dca], float:[0.213]
================

================
BitPrng(512).Next() x10
================
hex:[ee2ec...d7ab7], float:[0.930]
hex:[246b9...1d3c2], float:[0.142]
hex:[8ca24...c3699], float:[0.549]
hex:[f67ba...09c44], float:[0.963]
hex:[9121e...c9dc3], float:[0.567]
hex:[a84e9...ccba6], float:[0.657]
hex:[d85fb...3d685], float:[0.845]
hex:[b1ae9...658c8], float:[0.694]
hex:[b4987...cbd8f], float:[0.705]
hex:[cfde0...6cdca], float:[0.812]
================

================
BitPrng(1023).Next() x10
================
hex:[8d3b2...d7ab7], float:[0.069]
hex:[2ace1...1d3c2], float:[0.334]
hex:[4be9e...c3699], float:[0.593]
hex:[1270b...09c44], float:[0.144]
hex:[6bbfa...c9dc3], float:[0.842]
hex:[63f6a...ccba6], float:[0.781]
hex:[e8b14...3d685], float:[0.114]
hex:[3016a...658c8], float:[0.376]
hex:[2eca7...cbd8f], float:[0.366]
hex:[2b99e...6cdca], float:[0.341]
================

================
BitPrng(1024).Next() x10
================
hex:[853ea...c05b1], float:[0.033]
hex:[cb46f...5e4b6], float:[0.794]
hex:[2b4a9...64197], float:[0.169]
hex:[6955a...976ac], float:[0.411]
hex:[21ed9...a3a95], float:[0.133]
hex:[6ec07...a8902], float:[0.027]
hex:[91b3b...5e05b], float:[0.569]
hex:[5ea78...04398], float:[0.370]
hex:[9d9e8...98c39], float:[0.616]
hex:[b7217...0618e], float:[0.715]
================

================
BitPrng(1025).Next() x10
================
hex:[1d813...c05b1], float:[0.922]
hex:[d946f...5e4b6], float:[0.424]
hex:[3b0a9...64197], float:[0.115]
hex:[fe55a...976ac], float:[0.497]
hex:[c2d9c...a3a95], float:[0.024]
hex:[a0ec0...a8902], float:[0.314]
hex:[66f3b...5e05b], float:[0.201]
hex:[c6a78...04398], float:[0.388]
hex:[255e8...98c39], float:[0.073]
hex:[5d217...0618e], float:[0.182]
================
```
</td></tr>
</table>

<table><caption><h5>Range of BitPrng(x) = 2ⁿ</h5></caption>
<tr><th scope="col">Sample/Test</th><th scope="col">Output</th></tr>
<tr><td>

Range of BitPrng(**_n_**) is 2<b><i>ⁿ</i></b>. (**_including_** 0 and 2ⁿ-1).  
⚠️ Unconfirmed past 20-bits since following the chain starts to slow down significantly...
```python
for bitz in range(1, 21) : 
    prng = BitPrng(bitz)
    start = end = count = 0
    while True : 
        end = prng.Next(end)
        count = count + 1
        if start==end : break
    print(f"[BitPrng({bitz: >3}) range] => expected:{2**bitz: >8}, actual:{count: >8}")
```
</td><td>

```
[BitPrng(  1) range] => expected:       2, actual:       2
[BitPrng(  2) range] => expected:       4, actual:       4
[BitPrng(  3) range] => expected:       8, actual:       8
[BitPrng(  4) range] => expected:      16, actual:      16
[BitPrng(  5) range] => expected:      32, actual:      32
[BitPrng(  6) range] => expected:      64, actual:      64
[BitPrng(  7) range] => expected:     128, actual:     128
[BitPrng(  8) range] => expected:     256, actual:     256
[BitPrng(  9) range] => expected:     512, actual:     512
[BitPrng( 10) range] => expected:    1024, actual:    1024
[BitPrng( 11) range] => expected:    2048, actual:    2048
[BitPrng( 12) range] => expected:    4096, actual:    4096
[BitPrng( 13) range] => expected:    8192, actual:    8192
[BitPrng( 14) range] => expected:   16384, actual:   16384
[BitPrng( 15) range] => expected:   32768, actual:   32768
[BitPrng( 16) range] => expected:   65536, actual:   65536
[BitPrng( 17) range] => expected:  131072, actual:  131072
[BitPrng( 18) range] => expected:  262144, actual:  262144
[BitPrng( 19) range] => expected:  524288, actual:  524288
[BitPrng( 20) range] => expected: 1048576, actual: 1048576
```
</td></tr>
</table>