### 개발노트, 작업팁 등을 기록하기 위한 Github Wiki 관리법
* github.io 개설
    * New repository에 ongrjoe.github.io 개설
    * README.md가 초기 페이지. (index.html을 생성시 index가 초기 페이지로 변경)
* ongrjoe.github.io의 Wiki 생성
    * Wiki page 작성 후 README.md에 링크 삽입


### 자동 업데이트 스크립트
```csh
#!/bin/csh
set date = `date`

foreach r (apps NHPOMWAD)
cd $r
git pull --no-edit
git add .
git commit -m "from radio $date"
git push
cd ..
end
```