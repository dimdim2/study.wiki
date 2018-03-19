# ReactiveX 간단? 소개
- ReactiveX는 *observable sequences*를 이용하여 비동기 및 이벤트 기반의 프로그램을 작성하기 위한 라이브러리이다. (ㅇㅇ?)
- Oberver 패턴을 확장하여 순차적인 데이터 또는 이벤트의 처리를 지원할 뿐만 아니라, 저수준의 비동기/Concurrent/병렬처리 등을 추상화하여 선언적으로(쉽게??) 처리할 수 있는 *Operator*들을 제공한다. (ㅇㅇ???)
- 그리고 더 난해하고 상세한 내용이 있지만, 이 하 긴말은 생략!?
<br>

# Why Use Observables?
- ReactiveX의 Overvable 모델(객체?)을 사용하면, 비동기 이벤트 스트림을 배열을 처리하는 것 처럼 간단하게 처리할 수 있다. 
- callback hell 로 부터 벗어 날 수 있다. (ps. ES6의 promise만 사용해도 대부분의 callback hell로 부터 벗어 날 수 있긴함!)

### Observables Are Composable
- Java Future의 구린 부분을 ReativeX는 나이스하게 처리한다. 
  ㄴ java 의 Future 와 비교하고 있는데... java8에 Promise와 유사한 CompletableFuture가 추가된 관계로 그닥 설득력 없음!

### Observables Are Flexible
- ReactiveX의 Overvable은 단건의 이벤트(데이터) 뿐만 아니라 순차적인 이벤트(데이터) 스트림도 처리할 수 있다. 
- Observable은 sync/pull 에 대한 async/push의 쌍대(dual)이다?? (수학적인 대칭관계를 말하는건가??????????)

|event | Iterable (pull) | Observable (push) |
|------|-----------------|-------------------|
|retrieve data | T next() | onNext(T)|
|discover error | throws Exception | onError(Exception)|
|complete | !hasNext() | onCompleted()|

### Observables Are Less Opinionated
- Obervable은 특정 기술/환경(동기/비동기/Blocking/NoBlocking 등등)을 강요하지 않으며, 그런 것들과 상관없이 일관된 방식으로 이벤트(데이터)를 처리할 수 있게 도와준다. 
- 아래의 메소드가 어떻게 구현될 것인가?
```java
public Observable<data> getData();
```
    - does it work synchronously on the same thread as the caller?
    - does it work asynchronously on a distinct thread?
    - does it divide its work over multiple threads that may return data to the caller in any order?
    - does it use an Actor (or multiple Actors) instead of a thread pool?
    - does it use NIO with an event-loop to do asynchronous network access?
    - does it use an event-loop to separate the work thread from the callback thread?
> Observable의 관점에서는 아무래도 상관없음! (ps. 어떤 방식으로 구현되던 일관된 방식을 지원한다는 이야기인 것 같은데...)

### Callbacks Have Their Own Problems
- Future.get 메소드의 비율성을 callback을 이용하여 해결할 수 있지만, 좀 구리구리하다. (ps. Promise / CompletableFuture는 나름 괜찮은데...)

### ReactiveX Is a Polyglot Implementation
- 그래 니 똥 굵다!
<br>

# Reactive Programming
- ReactiveX는 filter/select/transform/combine 그리고 Observable들을 조합할 수 있는 다양한 operator들을 제공한다. 
- Observable 클래스를 Iterable(pull 방식)의 push 버전이라고 생각할 수 있다. 
  - Iterable의 경우 consumer가 데이터가 pull 할때, producer가 데이터를 전달할때 까지 blocking 되지만,
  - 반면, Obervable은 producer가 데이터를 consumer 에게 push 하면, 그때 그때 전달된 데이터를 처리한다.

- Iterable 과 Observable 비교 예제 코드
![](https://lh4.googleusercontent.com/BeOSyD8sPaIEO7Kd9mp1tHlwLZo8WJ0vQzO_qerZBhPeV7b6Q6NENvW9QsU7uVIaRVeup7SchIwbRQ=w1440-h1110)

- Observable은 GOF의 Observer 패턴에 두가지 기능(semantic)을 추가하여, Iterable 타입과 매칭된다. 
  - producer가 데이터(이벤트) 스트림의 끝을 알려서 consumer가 처리할 수 있게 하였다. 
  - producer가 에러를를 전달하여 consumer가 에러를 처리할 수 있게 하였다. 
> 이러한 추가기능을 통해서, ReactiveX harmonizes the Iterable and Observable types. The only difference between them is the direction in which the data flows. This is very important because now any operation you can perform on an Iterable, you can also perform on an Observable.
