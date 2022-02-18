Simple UTC and Local(without DST) timezones.  
So that no need to install pytz.  
<br>

Sample
```python
if __name__ == "__main__" : 
    epoch = datetime.datetime(1970,1,1).replace(tzinfo=UTC())
    print(f"epoch:     {epoch.isoformat()}")
    print(f"localised: {epoch.astimezone(Local()).isoformat()}")
```
<br>

Output
```
epoch:     1970-01-01T00:00:00+00:00
localised: 1970-01-01T08:00:00+08:00
```
\* Yes, I live in GMT+08:00. 😅
