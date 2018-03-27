# Observable
- ReactiveX에서 옵저버는 Observable을 구독하며, Obseravable이 배출하는 하나 또는 연속된 이벤트(데이터)에 옵저버는 반응한다.
- 이러한 패턴은 concurrent한 연산을 쉽게 구현할 수 있게 한다. (푸쉬 & 비동기적인 처리 때문)

### Marble diagram
![Marble Diagram](http://reactivex.io/assets/operators/legend.png)

<br>

# Background
- ReactiveX 에서는 Observer에 의해 많은 연산들이 임의의 순서로 병렬 실행되고 결과는 나중에 처리된다. 
- Observable에 데이터를 조회/변환 하는 메커니즘을 정의하고, Observer가 Observable을 subscribe 하면, ...
- 이런 접근은 각각의 task 간에 의존성을 제거하고, concurrent한 처리를 가능하게 한다. 
- 결과 적으로 효율적인 처리를 가능하게 한다. 
- 이 문서에서는 Async 프로그래밍과 설계 모델과 관련한 용어로 아래와 같은 용어를 사용한다. 
    + An observer subscribes to an Observable. 
    + An Observable emits items or sends notifications to its observers by calling the observers’ methods.

<br>

# Establishing Observers
- 일반적인 메소드 호출은 다음과 같은 흐름으로 처리된다. 
    1. 메소드를 호출하고 
    2. 리턴값을 변수에 저장하고
    3. 그 변수를 이용하여 뭔가를 처리한다. 
```groovy
// make the call, assign its return value to `returnVal`
returnVal = someMethod(itsParameters);
// do something useful with returnVal
```
<br>

- 반면 Reactive 프로그래밍에서는 아래와 같이 처리한다. 
    1. 비동기 호출의 결과값으로 뭔가를 처리하는 메소드(Observer)를 정의한다.
    2. 비동기 호출을 정의하는 Observable을 만든다. 
    3. Subscribing을 통해 Observer를 Observable에 연결 시킨다. (또한 Observable의 동작을 초기화 한다.)
    4. 비동기 호출 결과로 이벤트(데이터)가 Observable에 의해 방출되면, 그 데이터를 Observer가 처리한다. 
``` groovy
// defines, but does not invoke, the Subscriber's onNext handler
// (in this example, the observer is very simple and has only an onNext handler)
def myOnNext = { it -> do something useful with it };
// defines, but does not invoke, the Observable
def myObservable = someObservable(itsParameters);
// subscribes the Subscriber to the Observable, and invokes the Observable
myObservable.subscribe(myOnNext);
// go on about my business
```

### onNext, onCompleted, and onError
- subscribe 메소드를 통해 Observer를 Observable에 연결한다. 
- Observer는 아래의 메소드들을 구현한다. 
    - onNext: 이벤트가 발생할 때마다 호출한다. 
    - onError: 에러가 발생한 경우 호출한다. 
    - onCompleted: 모든 이벤트가 정상적으로 종료된 경우 호출한다. 
- 관례에 따라 onNext를 방출(emission)이라 부르고, onCompleted/onError 는 알림(notification)으로 부른다. 
```groovy
def myOnNext     = { item -> /* do something useful with item */ };
def myError      = { throwable -> /* react sensibly to a failed call */ };
def myComplete   = { /* clean up after the final response */ };
def myObservable = someMethod(itsParameters);
myObservable.subscribe(myOnNext, myError, myComplete);
// go on about my business
```

### Unsubscribing
- ReactiveX 구현중에는 unsubscribe 메소드를 갖는 Subscriber라는 특별한 observer 인터페이스가 존재한다.
- unsubsctibe 메소드를 통해 Observable에 대한 구독을 해지하며, Observable을 구독중인 Observer가 더 이상 없다면 Observable은 이벤트를 배출을 중단한다.
- 연산자 체인을 통해 옵저버가 구독하고 있었던 Observable들이 더 이상 항목들을 배출하지 못하도록 체인 안에 연결된 링크들을 끊어 버린다.

### Some Notes on Naming Conventions
- 공식적인 스펙은 없지만, 언어별 구현체 간의 공통적으로 사용하는 관례가 있다. 
- 동일한 이름을 갖는 API가 ReactiveX 밖의 맥락에서는 다른 의미를 갖기도 한다. 
   + 예를 들어 onNext, onCompleted, onError 와 같은 onEvent 네이밍 패턴이 이벤트 핸들러 등록을 위한 메소드를 의미한다. 

<br>

# “Hot” and “Cold” Observables
- "Hot" Observable은 생성되자 마자 이벤트를 방출하기도 하기 때문에, 어떤 경우에는 항목들이 배출되는 중간부터 Observer가 Observable을 구독할 수 있다. 
- 반면 "Cold" Observable은 observer가 구독할때까지 기다렸다가 이벤트를 방출하여 observer가 모든 이벤트를 구독할 수 있도록 보장한다. 
- ReactiveX 구현체 중에서는 "Connetable"한 Obervable이 존재하며, connect 메소드가 호출 된 후에 이벤트가 방출된다. 

<br>

# Composition via Observable Operators
- ReactiveX의 진정한 힘은 operator들에 있다. 
- Observable이 방출하는 이벤트들을 변환, 결합, 조작하는 기능들을 제공한다. 
- 연속된 비동기 호출을 callback hell 없이 선언적인 방식으로 구성할 수 있게 한다. 

##### Creating Observables
- Create, Defer, Empty/Never/Throw, From, Interval, Just, Range, Repeat, Start, and Timer
##### Transforming Observable Items
- Buffer, FlatMap, GroupBy, Map, Scan, and Window
##### Filtering Observables
- Debounce, Distinct, ElementAt, Filter, First, IgnoreElements, Last, Sample, Skip, SkipLast, Take, and TakeLast
##### Combining Observables
- And/Then/When, CombineLatest, Join, Merge, StartWith, Switch, and Zip
##### Error Handling Operators
- Catch and Retry
##### Utility Operators
- Delay, Do, Materialize/Dematerialize, ObserveOn, Serialize, Subscribe, SubscribeOn, TimeInterval, Timeout, Timestamp, and Using
##### Conditional and Boolean Operators
- All, Amb, Contains, DefaultIfEmpty, SequenceEqual, SkipUntil, SkipWhile, TakeUntil, and TakeWhile
##### Mathematical and Aggregate Operators
- Average, Concat, Count, Max, Min, Reduce, and Sum
##### Converting Observables
- To
##### Connectable Observable Operators
- Connect, Publish, RefCount, and Replay
##### Backpressure Operators

### Chaining Operators
- 대부분의 operator들은 Observable 객체의 메소드로 호출되고 Observable 객체를 리턴한다. 
  + 연산자(메소드) 체인을 제공한다. 
- 빌더 패턴도 유사한 방식으로 메소드 체인을 제공하지만, 순서에 상관하지 않는다는 점이 Observable 연산자와 다르다. 
  + Observable의 연산자 사용에 있어서 순서가 중요하다. 

