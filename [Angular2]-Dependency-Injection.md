# Dependency Injection
- Angular는 DI framework를 가지고 있으며, DI를 이용하지 않고 angular 어플리케이션을 만드는건 불가능하다.

## Why dependency injection?
```js
export class Car {
  public engine: Engine;
  public tires: Tires;
  public description = 'No DI';
  constructor() {
    this.engine = new Engine();
    this.tires = new Tires();
  }
  // Method using the engine and tires
  drive() {
    return `${this.description} car with ` +
      `${this.engine.cylinders} cylinders and ${this.tires.make} tires.`;
  }
}
```
- 위의 Car 클래스는 생성자 함수에서 필요한 것들을 모두 직접 생성한다. 이는 Car 클래스를 깨지기 쉽게하고, 유연하지 않게하며, 테스트를 어렵게 만든다.
    + 만약 Egnine 클래스가 개선되어서, 생성자 함수에 파라미터가 추가된다면, Car 클래스를 수정해야만한다. (깨지기 쉽다!)
    + 특정 타이어 클래스에 종속되어 있기 때문에 다른 유형의 타이어 클래스를 사용할 수가 없다. (유연하지 않다!)
    + Car 클래스를 테스트하기 위해서는 숨겨진 의존성을 알아야 한다. 테스트 환경에서 Engine 클래스를 생성할 수 있어야 하며, Engine 클래스가 어떤것 들에 의존성을 갖는지 알아야 한다. 예를 들면 Engine 클래스를 만들기 위해 서버 API 호출이 필요하다면... (테스트가 어렵다!)

- 아래와 같이 Car 클래스의 생성자를 변경하면...
```js
public description = 'DI';

constructor(public engine: Engine, public tires: Tires) { }
```
- 아래와 같이 Car 객체를 만들어서 사용할 수 있게 되며...
```js
let car = new Car(new Engine(), new Tires());
```
- Engine 과 Tires 클래스 의존성에 대한 정의는 Car 클래스 자체로 부터 분리되어 진다??
  + API 규격이 동일한 Engine, Tires 클래스 라면, 어떤 것으로든 갈아 끼울 수 있다. (유연해졌다.)
  + Engine 클래스의 생성자가 변경되더라도, Car 클래스를 수정하지 않아도 된다 (외부의 변경에 대해서 잘 깨지지 않는다.)
     * 물론 client code는 약간의 수정이 필요할 수 있다.
```js
class Engine2 {
  constructor(public cylinders: number) { }
}
let bigCylinders = 12;
let car = new Car(new Engine2(bigCylinders), new Tires());
```
  + 의존성을 client code 에서 관리할 수 있어서 테스트가 쉬워진다. (mocking 이 쉬워진다.)
```js
class MockEngine extends Engine { cylinders = 8; }
class MockTires  extends Tires  { make = 'YokoGoodStone'; }

// Test car with 8 cylinders and YokoGoodStone tires.
let car = new Car(new MockEngine(), new MockTires());
```

### We just learned what dependency injection is.
- 클래스가 의존성을 갖는 것들을 직접 생성하지 않고, 외부로 부터 전달 받는 코딩 패턴을 전략패턴(Strategy Pattern) 이라고 한다.
- 전략 패턴을 사용하더라도, Engine, Tires, Car 클래스를 어떻게 생성하고 조합해야 하는지 알아야 한다.
- 해서 아래와 같이 객체 생성 및 조합을 담당하는 거대한 Factory 클래스를 만들었다. (Factory Pattern)
```js
import { Engine, Tires, Car } from './car';
// BAD pattern!
export class CarFactory {
  createCar() {
    let car = new Car(this.createEngine(), this.createTires());
    car.description = 'Factory';
    return car;
  }
  createEngine() {
    return new Engine();
  }
  createTires() {
    return new Tires();
  }
}
```
- 위 방식도 나쁘지는 않다. 하지만 어플리케이션이 거대해지면, Factory 클래스 또 한 거대해지고 복잡해진다.
- 해서 끝판왕으로 dependency injection framework 을 도입한다.
  + DI framework는 설정 및 코드에 따라 객체간의 의존성을 파악하여, 객체를 생성해주고 관리해준다.
```js
let car = injector.get(Car);
```
- 끝판왕 덕분에 Car 클래스는 Engine, Tires, 객체 생성에 대해서 몰라도 되며, client code 에서는 Car 클래스 생성에 대해서 몰라도 된다.
- 그리고 더이상 직접 거대한 Factory 클래스를 관리할 필요가 없다.

## Angular dependency injection
- Angular는 별도의 dependency injection 프레임워크 포함하고 있으며, 해당 DI 프레임워크는 독립적인 모듈로 다른 어플리케이션과 프레임워크와 같이 사용 가능하다.
- https://angular.io/docs/ts/latest/guide/dependency-injection.html#!#angular-dependency-injection 예제 참고
- Hero 데이터를 조회하기 위한 서비스 클래스 추가
  + Angular에서 서비스는 Angular Injector에 등록되기 전에는 단지 class일 뿐이다.
```js
// app/hero.service.ts
import { Injectable } from '@angular/core';
import { HEROES }     from './mock-heroes';
@Injectable() // 서비스 클래스를 위한 데코레이터
export class HeroService {
  getHeroes() { return HEROES;  }
}
```

### Configuring the injector
- Angular injector는 bootstrap 프로세스 과정에서 자동으로 생성된다.
  + AppModule에 등록된 providers 메타 데이터 및 의존관계에 있는 모듈의 설정에 따라 injector를 구성한다.
```js
// app/main.ts
platformBrowserDynamic().bootstrapModule(AppModule);
```

### Registering providers in an NgModule
```js
// app/app.module.ts
@NgModule({
  imports: [
    BrowserModule
  ],
  declarations: [
    AppComponent,
    CarComponent,
    HeroesComponent,  // HeroesComponent import
    HeroListComponent,
    InjectorComponent,
    TestComponent,
    ProvidersComponent,
    Provider1Component,
    Provider3Component,
    Provider4Component,
    Provider5Component,
    Provider6aComponent,
    Provider6bComponent,
    Provider7Component,
    Provider8Component,
    Provider9Component,
    Provider10Component,
  ],
  providers: [  // providers 설정
    UserService,
    { provide: APP_CONFIG, useValue: HERO_DI_CONFIG }
  ],
  bootstrap: [ AppComponent, ProvidersComponent ]
})
export class AppModule { }
```

### Registering providers in a component
```js
// app/heroes/heroes.component.ts
import { Component }          from '@angular/core';

import { HeroService }        from './hero.service';

@Component({
  selector: 'my-heroes',
  providers: [HeroService], // HeroService에 대한 provider 등록
  template: `
  <h2>Heroes</h2>
  <hero-list></hero-list>
  `
})
export class HeroesComponent { }
```

### When to use the NgModule and when an application component?
- NgModule에 등록된 provider는 root injector에 등록된다.
  + NgModule에 등록된 모든 provider 들은 어플리케이션 어디서든 접근 가능하다??
- 반면, 컴포넌트에 등록된 provider는 해당 컴포넌트와 자식 컴포넌트에서만 사용 가능하다.
  + 따라서 APP_CONFIG 서비스는 어플리케이션 전체에서 사용 가능하지만, HeroService는 그렇지 않다.
> 좀 더 자세한 내용은 https://angular.io/docs/ts/latest/cookbook/ngmodule-faq.html#!#q-root-component-or-module 참고

### Preparing the HeroListComponent for injection
- HeroService를 inject 받아서 사용하도록 HeroListComponent를 수정
```js
// app/heroes/hero-list.component.ts
import { Component }   from '@angular/core';
import { Hero }        from './hero';
import { HeroService } from './hero.service';
@Component({
  selector: 'hero-list',
  template: `
  <div *ngFor="let hero of heroes">
    {{hero.id}} - {{hero.name}}
  </div>
  `
})
export class HeroListComponent {
  heroes: Hero[];
  // @Component 데코레이터와 생성자 파라미터에 의해서,부모 컴포넌트인 HeroesComponent의 provider인 HeroService를 injection 받음
  constructor(heroService: HeroService) {
    this.heroes = heroService.getHeroes();
  }
}
```

### Implicit injector creation
- Injector를 직접 생성하는 예제
```js
injector = ReflectiveInjector.resolveAndCreate([Car, Engine, Tires]);
let car = injector.get(Car);
```

### Singleton services
- injector의 scope 안에서 각각의 서비스는 싱글턴 인스턴스다.
- 위 예제는 HeroesComponent와 HeroListComponent에서 하나의 HeroService 인스턴스를 공유한다.
- 그렇지만, Angular DI는 계층구조(hierarchical)의 인젝션 시스템을 가지고 있어서, nested injector들은 별도의 서비스 인스턴스를 가질 수 있다.
  + 자세한 내용은 https://angular.io/docs/ts/latest/guide/hierarchical-dependency-injection.html 참고

### Testing the component
- DI의 최대 강점은 test 코드를 쉽게 만들 수 있게 하다는 것이다.
- 예를 들면 아래와 같이 서비스 클래스를 mocking 할 수 있다.
```js
let expectedHeroes = [{name: 'A'}, {name: 'B'}]
let mockService = <HeroService> {getHeroes: () => expectedHeroes }

it('should have heroes when HeroListComponent created', () => {
  let hlc = new HeroListComponent(mockService);
  expect(hlc.heroes.length).toEqual(expectedHeroes.length);
});
```

### When the service needs a service
- HeroService도 다른 서비스를 injection 받아서 사용할 수 있다.
```js
import { Injectable } from '@angular/core';
import { HEROES }     from './mock-heroes';
import { Logger }     from '../logger.service';
@Injectable()
export class HeroService {
  // logger 서비스를 injection 받는다.
  constructor(private logger: Logger) {  }
  getHeroes() {
    this.logger.log('Getting heroes ...');
    return HEROES;
  }
}
```

### Why @Injectable()?
- @Injectable 데코레이터는 클래스가 injector에 의해 서비스들을 injection 받을 수 있음을 명시한다.
  + 초기 HeroService 버전은 @Injectable 데코레이터를 생략할 수 있다. 하지만 Logger 서비스를 injection 받는 HeroService는 Logger 서비스를 injection 받지 못해서 초기화에 실패할 것이다.
> Angular는 관례적으로 서비스 injection 여부를 떠나서 @Injectable() 데코레이터를 모든 서비스 클래스에 추가하는 것을 권장한다.

- @Component, @Directive, @Pipe 데코레이터는 모두 @Injectable 데코레이터의 subtype 이다. 해서 HeroesComponent에 @Injectable 데코레이터 없음에도 HeroService를 injection 받을 수 있는거임.

## Creating and registering a logger service
- Logger 서비스 추가
```js
// app/logger.service.ts
import { Injectable } from '@angular/core';
@Injectable()
export class Logger {
  logs: string[] = []; // capture logs for testing
  log(message: string) {
    this.logs.push(message);
    console.log(message);
  }
}
```

```js
// AppModule 클래스의 데코레이터에 Logger 서비스를 위한 provider 추가
providers: [Logger]
```

## Injector providers
- Injector는 서비스들을 생성하기 위해 provider들에 의존하며, provider는 Injector가 서비스를 어떻게 생성할지에 대한 레시피이다.

- 아래의 예제는 Logger 클래스 자체가 provider임을 나타낸다. (Logger 클래스 생성자를 이용하여 서비스를 생성한다.)
```js
providers: [Logger]
```
- 위 방법 이외에도 provider 다양한 방법이 존재한다.
  + 대체(확장된) 클래스를 이요하는 방식
  + Factory 함수를 이용한 방식
  + 등등...

### The Provider class and provide object literal
```js
providers: [Logger] // 아래 코드의 단축 표기법임

// 위의 코드를 풀어서 쓰면...
[{ provide: Logger, useClass: Logger }]
```
- 두번째 예제는 provider definition object를 사용한 예제이며, provider는 서비스를 생성하기 위한 레시피라고 생각할 수 있다.

### Alternative class providers
- 아래와 같이 대체(확장) 클래스를 이용할 수 있다.
```js
// Logger 서비스에 의존성이 있는 서비스들은 BetterLogger 인스턴스를 injection 받게됨
[{ provide: Logger, useClass: BetterLogger }]
```

### Class provider with dependencies
- 서비스가 의존관계를 가지는 서비스를 provider에 직접 명시할 수 있다.
```js
@Injectable()
class EvenBetterLogger extends Logger {
  constructor(private userService: UserService) { super(); }

  log(message: string) {
    let name = this.userService.user.name;
    super.log(`Message to ${name}: ${message}`);
  }
}
```
```js
[ UserService,  // EvenBetterLogger 객체에 주입할 서비스 명시??
  { provide: Logger, useClass: EvenBetterLogger }]
```

### Aliased class providers
-  Alternative class provider와 비슷하지만, 약간 다르다. (그런데 굳이 이렇게 까지 해야 하나??)
  + 인터페이스 확장한 새로운 클래스로 서비스를 변경하고 싶은데, 기존 컴포는트들을 수정할 수 없고, 새로운 컴포넌트에서는 추가된 API를 사용하기 위해 NewLogger를 사용하면서 Singleton 인스턴스를 유지하기 위한 용도인 것 같은데...
```js
// 대체 클래스를 이용하는 경우...
[ NewLogger,
  // Not aliased! Creates two instances of `NewLogger`
  { provide: OldLogger, useClass: NewLogger}]

// Alias를 이용하면, OldLogger와 NewLogger 모두 동일한 Instance를 공유할 수 있다.
[ NewLogger,
  // Alias OldLogger w/ reference to NewLogger
  { provide: OldLogger, useExisting: NewLogger}]
```

### Value providers
- 클래스 대신 리터럴 객체를 바로 이용하고 싶은 경우
  + 굳이 클래스까지 필요 없는 경우 (귀찮으니까??)
  + 단순 value만 갖는 설정관리를 위한 서비스인 경우 유용할 듯
```js
// An object in the shape of the logger service
let silentLogger = {
  logs: ['Silent logger says "Shhhhh!". Provided via "useValue"'],
  log: () => {}
};
```
```js
[{ provide: Logger, useValue: silentLogger }]
```
> See more useValue examples in the Non-class dependencies and OpaqueToken sections.

### Factory providers
- 로그인 세션 혹은 특정 브라우저 환경에 따라서 동적으로 서비스가 생성되어야 하는 경우 factory provider를 사용한다.
- 인증 여부에 따라서 비밀스러운 Hero들의 노출 여부를 결정하는 HeroService 예제
```js
// app/heroes/hero.service.ts
constructor(
  private logger: Logger,
  private isAuthorized: boolean) { }

getHeroes() {
  let auth = this.isAuthorized ? 'authorized ' : 'unauthorized';
  this.logger.log(`Getting heroes for ${auth} user.`);
  return HEROES.filter(hero => this.isAuthorized || !hero.isSecret);
}
```

- HeroService 객체를 생성하기 위한 factory 함수와 그 것을 이용하는 provider 정의 추가
```js
// app/heroes/hero.service.provider.ts

// factory 함수도 DI의 은총을 받을 수 있다.
let heroServiceFactory = (logger: Logger, userService: UserService) => {
  return new HeroService(logger, userService.user.isAuthorized);
};

export let heroServiceProvider =
  { provide: HeroService,
    useFactory: heroServiceFactory,
    deps: [Logger, UserService] // factory 함수에 injection할 서비스들
  };
```

- 위에서 정의한 factory provider를 이용하도록 컴포넌트 코드 수정
```js
// app/heroes/heroes.component.ts
import { Component }          from '@angular/core';
import { heroServiceProvider } from './hero.service.provider';
@Component({
  selector: 'my-heroes',
  template: `
  <h2>Heroes</h2>
  <hero-list></hero-list>
  `,
  providers: [heroServiceProvider]
})
export class HeroesComponent { }
```

## Dependency injection tokens
- Injector 에 provider를 등록할 때, provider와 dependency injection token이 결합한다.
- dependency injection token은 injector에 서비스를 요청하기 위한 키값이며, 일반적으로 서비스의 클래스 타입값이 이용된다.
```js
// Injector를 직접 이요하는 경우.
heroService: HeroService = this.injector.get(HeroService);

// 생성자 함수 파라미터를 이용하는 경우
constructor(heroService: HeroService)
```

### Non-class dependencies
- application 설정과 같이 클래스가 아닌 단순 value만 갖는 서비스의 경우 사용하면 편하다?
  + angular1 에서 constant 와 같은 역할??
```js
// app/app-config.ts
export interface AppConfig {
  apiEndpoint: string;
  title: string;
}

export const HERO_DI_CONFIG: AppConfig = {
  apiEndpoint: 'api.heroes.com',
  title: 'Dependency Injection'
};
```

> typescript의 interface는 dependency injection token 값으로 사용이 불가능하다. (interface는 컴파일 단계에서만 존재함)

### OpaqueToken
- 해더 아래와 같이 OpaqueToken 을 이용하여 dependency injection token을 생성하여 사용한다.

- OpaqueToken을 이용하여 dependency injection token을 생성하는 예제
```js
import { OpaqueToken } from '@angular/core';

export let APP_CONFIG = new OpaqueToken('app.config');
```
- 위에서 생성한 dependency injection token을 사용하는 예제
```js
// provider 정의에서 사용하는 예제
providers: [{ provide: APP_CONFIG, useValue: HERO_DI_CONFIG }]

// 위 provider에 의해 생성된 서비스를 injection 받는 예제
constructor(@Inject(APP_CONFIG) config: AppConfig) {
  this.title = config.title;
}
```
> AppConfig 인터페이스는 DI에서 하는 역할은 없지만, typescript의 정적타입핑 제공을 위해서 필요하다. (약간 verbose한 느낌이 있긴함!)

## Optional dependencies
- 서비스에 대한 의존성을 갖고 있지만, 필수가 아닌 경우 사용하는 @Optional 데코레이터 에제
```js
import { Optional } from '@angular/core';

...

constructor(@Optional() private logger: Logger) {
  if (this.logger) {
    this.logger.log(some_message);
  }
}
```

## 정리
- 그러하다.


## Appendix: Working with injectors directly
- Injector 그 자체도 injection 가능한 앵귤라의 서비스이다.
- injector를 직접 사용하는 예제
```js
@Component({
  selector: 'my-injectors',
  template: `
  <h2>Other Injections</h2>
  <div id="car">{{car.drive()}}</div>
  <div id="hero">{{hero.name}}</div>
  <div id="rodent">{{rodent}}</div>
  `,
  providers: [Car, Engine, Tires, heroServiceProvider, Logger]
})
export class InjectorComponent {
  car: Car = this.injector.get(Car);
  heroService: HeroService = this.injector.get(HeroService);
  hero: Hero = this.heroService.getHeroes()[0];

  constructor(private injector: Injector) { }

  get rodent() {
    let rousDontExist = `R.O.U.S.'s? I don't think they exist!`;
    return this.injector.get(ROUS, rousDontExist); // injector.get 메소드의 두번째 파라미터는 서비스를 찾을 수 없을 때 리턴되는 기본 값임!
  }
}
```
- 위 코드는 Service Locator 패턴의 한 예이다. (https://en.wikipedia.org/wiki/Service_locator_pattern 참고)
- 가능하면, injector를 직접 사용하기 보다는 데코레이터와 생성자 파라미터를 이용한 방식을 사용하자.

## Appendix: Why we recommend one class per file
- 그러하다.
