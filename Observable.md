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