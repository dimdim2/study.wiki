# Subject
- Subject는 Observer 이면서, 동시에 Observable 이기도 하다. 
- 그래서 Reative 프로그래밍에서 Proxy 혹은 Gateway 와 같은 역할을 한다. 
- 또한 Cold Observable을 Subject로 subcribe 하여 Hot Observable로 변환하는 역할을 하기도 한다. 

<br>

# Varieties of Subject
- 모두 4종류의 Subject가 존재하며, 모든 구현체에 4종류 모두 구현되어 있는 것은 아니다. 

### AsyncSubject
- 소스 Observable이 정상적으로 완료된 시점에 마지막 값만 배출한다. 
- 소스 Observable에 에러가 발생하면, error notification을 전달한다. 

- 정상적으로 완료된 경우
![AsyncSubject Marble Diagram1](http://reactivex.io/documentation/operators/images/S.AsyncSubject.png)
- 에러가 발생한 경우
![AsyncSubject Marble Diagram2](http://reactivex.io/documentation/operators/images/S.AsyncSubject.e.png)

### BehaviorSubject
- BehaviorSubject를 구독한 시점 직전에 소스 Observable이 배출한 값을 초기값으로 해서 순차적으로 배출한다. 
   + Source Observable이 배출을 시작하기 전에 구독한 경우 생성시 전달할 기본값을 초기값으로 한다. 

- 정상적으로 완료된 경우
![BehaviorSubject Marble Diagram1](http://reactivex.io/documentation/operators/images/S.BehaviorSubject.png)
- 에러가 발생한 경우
![BehaviorSubject Marble Diagram2](http://reactivex.io/documentation/operators/images/S.BehaviorSubject.e.png)


### PublishSubject
- PublishSubject는 구독한 이후에 소스 Observable이 배출하는 값을 순차적으로 배출한다. 
   + 일반적인 Message Queue 와 유사하다. 

- 정상적으로 완료된 경우
![PublishSubject Marble Diagram1](http://reactivex.io/documentation/operators/images/S.PublishSubject.png)
- 에러가 발생한 경우
![PublishSubject Marble Diagram2](http://reactivex.io/documentation/operators/images/S.PublishSubject.e.png)

### ReplaySubject
- ReplaySubject는 Observer가 구독한 시점과 관계 없이 소스 Observable이 배출한 모든 항목들을 모든 옵저버에게 배출한다. 
- 내부적으로 버퍼가 존재하며, 소스 Observable이 배출한 데이터들이 버퍼를 넘어가거나 특정 시간이 지난 데이터들을 LRU 형태로 버리도록 만들 수 있다. 
- Observer로서 ReplaySubject를 사용하는 경우 멀티 쓰레드 환경에서 onNext 메소드를 호출하지 않도록 주의해라. (순서 보장을 위함)
![ReplaySubject Marble Diagram1](http://reactivex.io/documentation/operators/images/S.ReplaySubject.png)

