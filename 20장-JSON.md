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
- 추가 매개변수 1 : **필터(replacer)**에 해당되며 배열, 함수를 사용할 수 있다. (해당 key 값만 JSON 문자열로 직렬화 한다)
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

**직렬화 심화하기**
- 객체에 ```toJSON()``` 메서드를 추가할 수 있다. (예 : ```new Date().toJSON())```)
- ```toJSON()``` 메서드가 있을 경우 호출하여 리턴된 값을 사용하고 없을 경우 기본 직렬화 방법을 사용한다.
- 필터 함수에 전달되는 값은 ```toJSON()``` 메서드에서 반환된 값에 해당된다.

```javascript
var album = {
  title: 'X',
  release: 2015,
  songs: ['Sing', 'Sang', 'Song'],
  toJSON: function() {
    return this.title;
  }
};

var jsonText = JSON.stringify(album);

console.log(jsonText); // 'X'

```

#### 20.2.3 파싱 옵션
- ```parse()``` 메서드에 매개변수를 추가할 수 있다.
- ```stringify()```에서 사용하는 **필터(replacer)** 함수와 형식은 같으나 구분을 위해 **리바이버(reviver)** 함수라 부른다.
- 매개변수로 key - value 값을 받으며 반환 값도 있다.