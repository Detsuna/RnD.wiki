Custom (dictionary / key:value) formatter.  
Implements `IFormatProvider, ICustomFormatter`.  
Includes property access by index/key/name.  
Works with interpolated strings as well.  
\* A bit like `DataBinder.Eval` but **_much more_** lenient.  
<br/>

`Faux` object/class which has :
* "proper" auto-property `prop`
* `Dictionary` with key `dict`
* anonymous object `anonymous`
* `List`
* array
```cs
public class Faux {
    public static Faux Item = new Faux();
    public IDictionary<String, Object> prop { get; set; } = new Dictionary<String, Object>() {
        { "dict" , new { anonymous = new List<Object>(){
            new object[] { DateTimeOffset.UnixEpoch}
        } } }
    };
}
```
<br/>

"proper" index/key/name access
```cs
[TestMethod]
public void Prop() {
    DateTimeOffset actual, expected = DateTimeOffset.UnixEpoch;

    actual = (DateTimeOffset)Faux.Item.GetProperty("prop.[\"dict\"].anonymous[0][0]");
    Assert.AreEqual(expected, actual);

    actual = (DateTimeOffset)KeyString.Eval(Faux.Item, "prop.[\"dict\"].anonymous[0][0]");
    Assert.AreEqual(expected, actual);
}
```
<br/>

arbitrary seperators but still works
```cs
[TestMethod]
public void Format() {
    String actual, expected = DateTimeOffset.UnixEpoch.ToString("O");

    actual = String.Format(KeyString.Provider, "{0:prop.dict.anonymous.0.0:O}", Faux.Item);
    Assert.AreEqual(expected, actual, false, CultureInfo.InvariantCulture);

    actual = KeyString.Format($"{Faux.Item:[prop'dict']anonymous\"0\".0:O}");
    Assert.AreEqual(expected, actual, false, CultureInfo.InvariantCulture);

    actual = "{\"prop]dict'anonymous.0[0:O}".FormatKeys(Faux.Item);
    Assert.AreEqual(expected, actual, false, CultureInfo.InvariantCulture);
}
```