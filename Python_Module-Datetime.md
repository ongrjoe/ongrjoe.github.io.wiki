### 시간함수
* epoch(1970-01-01T00부터의 초. default는 local timezone, **UTC아님**
* ISO format (YYYY-MM-DDTHH(:MM:SS)) 에서 datetime 변수로 변환 (UTC로 셋팅)
```python
def iso2dt(tlist):
    return [datetime.datetime.fromisoformat(t).replace(tzinfo=datetime.timezone.utc) 
            for t in tlist]
```
* datetime 변수, timestamp, ISO format 변환
```python
def dt2ts(tlist):
    return [t.timestamp() for t in tlist]
def ts2dt(tlist):
    return [datetime.datetime.utcfromtimestamp(t).replace(tzinfo=datetime.timezone.utc) 
            for t in tlist]
def dt2iso(tlist):
    return [datetime.datetime.isoformat(t)[0:13] for t in tlist]    
def dt2iso2(tlist):
    return [datetime.datetime.isoformat(t) for t in tlist]    
def iso2ts(tlist):
    dt=iso2dt(tlist)
    return dt2ts(dt)
def ts2iso(tlist):
    dt=ts2dt(tlist)
    return dt2iso(dt)
def ts2iso2(tlist):
    dt=ts2dt(tlist)
    return dt2iso2(dt)
```
* [Arrow module for time](https://stackabuse.com/converting-strings-to-datetime-in-python/)
