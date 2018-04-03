# Creating Observables
- Create — create an Observable from scratch by calling observer methods programmatically
- Defer — do not create the Observable until the observer subscribes, and create a fresh Observable for each observer
    ㄴ subscribe 메소드를 호출할때 마다 새로운 Observable이 생성이됨!
- Empty/Never/Throw — create Observables that have very precise and limited behavior
- From — convert some other object or data structure into an Observable
- Interval — create an Observable that emits a sequence of integers spaced by a particular time interval
- Just — convert an object or a set of objects into an Observable that emits that or those objects
- Range — create an Observable that emits a range of sequential integers
- Repeat — create an Observable that emits a particular item or sequence of items repeatedly
- Start — create an Observable that emits the return value of a function
- Timer — create an Observable that emits a single item after a given delay

<br>

# Transforming Observables
### Map
- Observable이 방출하는 데이터를 변화하는 함수를 이용하여 변환된 값을 방출하는 Observable을 리턴한다. 
![Map Marble Diagram](http://reactivex.io/documentation/operators/images/map.png)
```javascript
Rx.Observable.range(0, 5).map(function(n) { return n * 2; });  // 0, 2, 4, 6, 8
```

### groupBy
- Observable을 Observable 집합으로 나눕니다. 각 Observable은 원래 Observable과 다른 그룹의 항목을 방출하며 키별로 구성됩니다.
![GroupBy Marble Diagram](http://reactivex.io/documentation/operators/images/groupBy.png)
```javascript
var delay = 0;
Rx.Observable.from([{key:'a', value:1}, {key:'a', value:2}, {key:'b', value:3}, {key:'a', value:4}, {key:'c', value:5}, {key:'b', value:6}])
  .groupBy(x => x.key)
  .subscribe(o => {
    delay += 100;
  	o.delay(delay).subscribe(x => console.log(x.key + ":" + x.value))}
  )
```

### FlatMap
- Observable에 의해 방출된 데이터를 Observable로 변환한 다음, 단일 Observable로 flatten 한다. 
![FlatMap Marble Diagram](http://reactivex.io/documentation/operators/images/flatMap.c.png)
```javascript
// Flatten( Observable.range(0, 0), Observable.range(0, 1), Observable.range(0, 2) )
// => 0, 0, 1, 0, 1, 2
Rx.Observable.of(1,2,3)
  .flatMap(x => Rx.Observable.range(0, x))
  .subscribe(x => console.log(x));
```

### Scan
![Scan Marble Diagram](http://reactivex.io/documentation/operators/images/scan.png)
```javascript
// 1, (1 + 2), (1 + 2 + 3) => 1, 3, 6
Rx.Observable.range(1, 3)
    .scan((acc, x) => acc + x)
    .subscribe(x => console.log(x));
```

<br>

# Filtering Observables
### Distinct (distinctUntilChanged)
- SQL의 distinct와 유사 (중복 제거)
![Distinct Marble Diagram]](http://reactivex.io/documentation/operators/images/distinct.png)
```javascript
// 42, 24
Rx.Observable.fromArray([42, 24, 42, 24])
    .distinct()
    .subscribe(x => console.log(x));
```

### Single
- find 혹은 findFirst 와 유사
![Single Marble Diagram](http://reactivex.io/documentation/operators/images/firstN.png)
```javascript
Rx.Observable.range(0, 10)
    .first(x => x % 2 === 1)
    .subscribe(x => console.log(x))
```

### Skip
- 최초 N개의 이벤트 제거
![Skip Marble Diagram](http://reactivex.io/documentation/operators/images/skip.png)

# Combining Observables
### Zip, zipWith
- 지정된 함수를 통해 여러 Observable들의 이벤트(데이터)를 결합하고 함수의 결과를 기반으로 각 조합에 대해 단일 항목을 방출하는 Observable을 리턴한다. 
    + zip은 static factory 메소드와 유사하고, zipWith 는 Observable 객체의 메소드...
![Zip Marble Diagram](http://reactivex.io/documentation/operators/images/zip.png)
```javascript
var range = Rx.Observable.range(0, 5);

// "0:1:2", "1:2:3", "2:3:4"
var source = Rx.Observable.zip(
    range,
    range.skip(1),
    range.skip(2),
    function (s1, s2, s3) {
        return s1 + ':' + s2 + ':' + s3;
    }
);

// RxJs 에는 없는 연산자이지만... 있다면 아래와 같은 형태일 듯
var source = range.zipWith(
    range.skip(1),
    function (s1, s2) {
        return s1 + ':' + s2;
    }
);
```

### combineLatest
- 두 Observable 중 하나에 의해 항목이 방출 될 때, 각 Observable이 방출 한 최신 항목을 지정된 함수를 통해 결합하고이 함수의 결과에 따라 항목을 내 보냅니다
![combineLatest Marble Diagram](http://reactivex.io/documentation/operators/images/combineLatest.png)
```javascript
var source1 = Rx.Observable.interval(100)
    .map(function (i) { return i; });

var source2 = Rx.Observable.interval(150)
    .map(function (i) { return i; });

// "0, 0", "1, 0", "2, 0", "2, 1"
source1.combineLatest(
        source2,
        function (s1, s2) { return s1 + ', ' + s2; }
    )
    .take(4)
    .subscribe(x => console.log(x));
```

### withLatestFrom
- combineLatest와 대칭 관계?
    + [긴말 생략!](http://rxmarbles.com/#withLatestFrom)

### switchOnNext
![switchOnNext Marble Diagram](http://reactivex.io/documentation/operators/images/switchDo.png)

<br>

# Observable Utility Operators
### delay
- Observable의 방출을 특정 시간만큼 지연시켜 방출하는 Observable을 리턴한다. 
```javascript
var source = Rx.Observable.range(0, 3)
    .delay(new Date(Date.now() + 1000)) // 1초 지연후 방출!
    .subscribe(x => console.log(x));
```

<br>

# Conditional and Boolean Operators
### Amb
- [긴말 생략!](http://reactivex.io/documentation/operators/amb.html)
```javascript
// foo, foo, foo
Rx.Observable.amb(
  Rx.Observable.interval(500).map(x => 'bar').take(3),        
  Rx.Observable.interval(200).map(x => 'foo').take(3)
).subscribe(x => console.log(x))
```

### TakeWhile
- 조건에 맞는 이벤트까지 방출하고 그 이후의 이벤트는 버린다. 
![TakeWhile Marble Diagram](http://reactivex.io/documentation/operators/images/takeWhile.c.png)

<br>

# Mathematical and Aggregate Operators
### reduce
[긴말생략](http://rxmarbles.com/#reduce)
```javascript
// 1 + 2 + 3 => 6
Rx.Observable.range(1, 3)
    .reduce(function (acc, x) {
        return acc * x;
    }, 1)
    .subscribe(x => console.log(x))
```

### collect
![collect Marble Diagram](http://reactivex.io/documentation/operators/images/collect.png)

### concat
- 복수의 Observable을 연결한다. 
![concat Marble Diagram](http://reactivex.io/documentation/operators/images/concat.png)

<br>

# 참고자료
- [반응형(동적) Marble Diagram](http://rxmarbles.com/#withLatestFrom)
- [JSFiddle Play Ground](https://jsfiddle.net/c7Lpj3a1/1101/)

