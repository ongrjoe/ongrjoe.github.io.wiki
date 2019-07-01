# Lectures
* https://techreviewtips.blogspot.com/2017/10/04-01b-2.html
* http://blog.naver.com/PostView.nhn?blogId=cjh226&logNo=221028320134&categoryNo=17&parentCategoryNo=0&viewDate=&currentPage=1&postListTopCurrentPage=1&from=section


***
## 문법
### for loop 반복문에 사용하는 range(), enumerate(), linspace(), linrange() 함수
* https://rfriend.tistory.com/tag/Python%20%EC%9D%BC%EC%A0%95%20%EA%B0%84%EA%B2%A9%EC%9D%98%20%EC%88%98%20%EC%83%9D%EC%84%B1%20%ED%95%A8%EC%88%98

***
## Function
### dynamic parameter for def
```
def test(*args, **kwargs):
    a=args
    kwa=kwargs
    print(a)
    print(kwa)
    print(model,case)
    if case:
        print(case)

test(model='aaa')
test(case='bbb')
test(zzz='zzz')
```
### string으로 variable 이름 설정
```
aa=['test','test2']

test=1
for a in aa:
    try:        ### error prevent
        print(a,globals()[a])
    except:
        print('no')
```