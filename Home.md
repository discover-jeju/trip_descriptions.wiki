# 제약과 규칙
* 구두점 남발 금지 
    * 특문 ○, <>, [], * 불필요한 큰따옴표, 불필요한 유니코드 

* 줄 간격 
    * 시를 쓰지 말 것. 문장이 안 끝났는데 개행을 삽입하면 안 됨. 

* 공백 
    * 줄 끝에 공백을 넣지 말 것 
    * 습관적으로 공백 2개 이상 삽입하지 말 것 : ex) 큰__돌고래 
* 맞춤법 
    * http://alldic.daum.net/grammar_checker.do 한 번만 돌려주세요. 

* 인용 
    * 인용 원본의 출처를 그대로 베끼지 말 것. 10번 확인하세요!!! 꺼진 불도 다시 보자! 

* 동영상 
    * youtube의 경우 - 스샷과 함께 첨부. 
    * http://img.youtube.com/vi/유튭키/0.jpg

# Markdown (github) 사용법
* 투어 설명 수정
* https://github.com/discover-jeju/trip_descriptions 저장소
* https://github.com/discover-jeju/trip_descriptions/tree/master/docs 투어설명은 이쪽에 순번 대로 있다.
* ![editButton.png](http://s16.postimg.org/ns7io5p05/edit_Button.png) 연필 아이콘을 눌러 수정 가능. 파일 끝에 .md 인 것만 할 것
* 새 파일 생성 시 ![createmakrdown.png](http://s12.postimg.org/gfsgp03od/createmakrdown.png) Create new file 누르고
* 파일 명을 빈 칸을 누른 뒤 <제목>.md 형식으로 만든다. (ex. 양봉체험.md ) 

![editfilename.png](http://s15.postimg.org/xxa7qsrqz/editfilename.png)
## 외부자료 연결 (난이도 있음)
* 단순 링크 - ```[]()``` 순으로 쓰고 []와 ()사이에 각각 **링크가 있는 문장**과 **링크 주소**를 적어넣음

```
[kbs제주 야생일기-8분](https://www.facebook.com/profile.php?id=100008397526276)
```

* 이미지 링크 - ```![]()``` 순으로 쓰고 []와 () 사이에 각각 **사진의 설명**과 **사진의 주소**를 적어넣음.

```
![돌고래단체점프](https://scontent.xx.fbcdn.net/t31.0-8/14424912_1274132829287058_2999424655447114686_o.jpg#center)
```
* 동영상 링크
    * 스샷을 포함함
    * youtube 링크는 보통 ```http://www.youtube.com/watch?v=XXXXX``` 형식인데 XXXX가 youtube 동영상의 **키*임. 이하 youtube key라고 하겠음.
    * ```[![]()]()``` 과 같은 형식
        1. ```[![동영상 설명]()]()``` : 첫번째 [] 안엔 동영상의 설명을 적는다
        1. ```[![동영상 설명](http://img.youtube.com/vi/youtube_key/0.jpg)]()``` : 두번째 () 안엔 동영상의 설명을 적는다. 0.jpg는 youtube 쪽에서 자동 생성
        1. ```[![동영상 설명](http://img.youtube.com/vi/youtube_key/0.jpg)](https://www.youtube.com/watch?v=youtube_key)``` : 마지막으로 youtube key를 포함한 링크를 넣는다.
```
[![디스커버 제주 돌고래 탐사대 동영상](http://img.youtube.com/vi/EyehYqUnVz4/0.jpg)](https://www.youtube.com/watch?v=EyehYqUnVz4)
```

# markdown 동영상 설명
[![Markdown교육](http://img.youtube.com/vi/b-11kWCRydg/0.jpg)](https://www.youtube.com/watch?v=b-11kWCRydg)

(클릭해서 봅시다!)

* 약간 익숙하지 않을 수도 있지만 임의로 문서를 꾸미는 것을 제한하고 변경이력 관리가 용이한 매우 강력한 문서 저작 방법이므로 모두가 숙지하자!