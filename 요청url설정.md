|URL|Method|Page|
|:--:|:--:|:--:|
|`/api/`| GET|시작 페이지|
|`/api/login`|POST|로그인 요청|
|`/api/register`|POST|회원가입 요청|
|`/api/calendar`| GET|달력 페이지|
|`/api/diary`|POST|일기 작성|
|`/api/diary/{date}`|DELETE|일기 삭제|
|`/api/diary`|PATCH|일기 수정|
|`/api/diary/{date}`|GET|일기 내용 요청|
|`/api/diaries`|GET|전체 일기 리스트 요청|
|`/api/flower/`|GET|현재 달의 일기 갯수 및 최근 감정 요청|
|`/api/chart`|GET|원하는 달의 감정 카운트 요청|

<br>

`일기 작성`
1. Title과 Content를 입력받는다.
2. **/api/diary POST** 요청을 보낸다  

**Request Data Format**  
```js
{ 
  title:string,
  content: string,
  date: string (yyyy-mm-dd)
}
```
<br>

`일기 삭제`
**/api/diary/{date} DELETE** 요청을 보낸다  

**Response Data Format**  
```python
200 # success
400 # fail
```
<br>

`일기 수정`
1. Title과 Content를 입력받는다.
2. **/api/diary PATCH** 요청을 보낸다  

**Request Data Format**  
```js
{ 
  title:string,
  content: string,
  date: string (yyyy-mm-dd)
}
```
<br>

`일기 조회`
1. **/api/diary/{date} GET** 요청을 보낸다  

**Response Data Format**  
```js
{ 
  title:string,
  content: string
}
```
<br>

`전체 일기 조회`
1. **/api/diaries GET** 요청을 보낸다

emotion = ["행복", "슬픔", "중립", "놀람", "혐오", "분노", "공포"]

**Response Data Format**  
```js
[
  { 
    title:string,
    content: string,
    date:string,
    emotion:"행복"
  },
  { 
    title:string,
    content: string,
    date:string,
    emotion:"슬픔"
  },
  ...
]
```
<br>

`이번 달 꽃 조회`
1. **/api/flower GET** 요청을 보낸다

**Response Data Format**  
```js
{ 
  count:int,    // 이번 달 작성한 일기 횟수
  emotion: string  // 가장 최근에 작성한 일기의 감정
}
```

`원하는 달의 감정 카운트 요청`
1. **/api/chart?year=2021&month=12  GET** 요청을 보낸다
2. 원하는 년도와 달을 입력해서 요청한다

**Response Data Format**  
```js
{
    "공포": 2,
    "놀람": 1,
    "분노": 0,
    "슬픔": 0,
    "중립": 0,
    "행복": 0,
    "혐오": 16
}
```