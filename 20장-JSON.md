### 개요
- JSON은 언어가 아니라 **데이터 형식**이다.
- 프로그래밍 언어에서 **파싱**과 **직렬화**를 지원한다.

### 20.1 문법
- 단순한 값 : 문자열, 숫자, 불리언, null 해당, ```udefined```는 지원되지 앟는다.
- 객체 : 순서 있는 key - value 쌍이다.
- 배열 : 인덱스로 접근할 수 있는 순서 있는 목록이다.

### 20.2 파싱과 직렬화
- 직렬화 : JSON 문자열에 공백 & 들여쓰기 없으며 함수와 프로토타입 멤버, 값이 ```undefined```인 프로퍼티가 생략된다.
- 직렬화 되기 전 자바스크립트 객체와 파싱된 객체는 동일하지 않다.

#### 20.2.1 JSON 객체
- ```eval()``` : 사용하지 않는다.
- ```stringify()``` : 자바스크립트 객체를 JSON 문자열로 직렬화 한다.
- ```parse()``` : JSON 파싱하여 네이티브 자바스크립트 값으로 변환한다.
```javascript
var album = {
  title: 'X',
  release: 2015,
  songs: ['Sing', 'Sang', 'Song']
};

var jsonText = JSON.stringify(album);
var cloneAlbum = JSON.parse(jsonText);

console.log(jsonText); // {"title":"X","release":2015,"songs":["Sing","Sang","Song"]}
console.log(cloneAlbum);
```

#### 20.2.2 직렬화 옵션
- ```stringify()``` 메서드에 매개변수를 추가할 수 있다.
- 추가 매개변수 1 : **필터**에 해당되며 배열, 함수를 사용할 수 있다. (해당 key 값만 JSON 문자열로 직렬화 한다)
- 추가 매개변수 2 : JSON 문자열 들여쓰기를 조절한다.
```javascript
var album = {
  title: 'X',
  release: 2015,
  songs: ['Sing', 'Sang', 'Song']
};

var jsonTextArr = JSON.stringify(album, ['title', 'release']);

console.log(jsonTextArr); // {"title":"X","release":2015}

var jsonTextFunc = JSON.stringify(album, function(key, value) {
  switch (key) {
    case 'songs':
      return value.join('-');
    default:
      return value;
  }
});

console.log(jsonTextFunc); // {"title":"X","release":2015,"songs":"Sing-Sang-Song"}

var jsonTextTab = JSON.stringify(album, null, 8);

console.log(jsonTextTab); // 8칸 들여쓰기 되어 객체가 출력된다.
```

#### 20.2.3 파싱 옵션