# Architecture Overview
- angular는 html 과 typescript를 이용하여 클라이언트 어플리케이션을 만들기 위한 프레임워크이다.
    + javascript or dart 도 사용가능하며, 웹앱 뿐만 아니라 네이티브앱 개발도 가능하다???

- root module을 bootstrapping하여 app이 실행된다

- Angular2 구성
![](https://angular.io/resources/images/devguide/architecture/overview2.png)
    + Modules
    + Components
    + Templates
    + Metadata
    + Data binding
    + Directives
    + Service
    + Dependency Injection

## Modules
- Angular 앱은 모듈화 되어 있으며, Agnulars Modules 혹은 NgModules 라고 불리는 모듈시스템을 가지고 있아.
- 모든 angular 앱은 하나 이상의 모듈을 가지고 있으며, root module의 이름은 관례적으로 AppModule 이라는 이름을 갖는다.
- 일반적으로 angular 앱은 root module과 특정 도메인에 특화된 feature module들로 구성되어진다.
- angular module은 @NgModule decorator를 갖는 클래스이다.
> 데코레이터는 자바스크립트 클래스를 변경하는 함수다. 앵귤라는 클래스의 역할 및 동작방식을 설명하는 메타데이터를 클래스에 추가하기 위한 많은 데코레이터를 갖고있다. 

- NgModule은 메타데이터 객체를 전달받는 decorator 함수이다. 주요 메타데이터 속성은 아래와 같다.
    + declarations : 모듈에 포함된 View 클래스 목록 (component, directive, pipe)
    + exports : declarations에 정의된 것들 중에서 다른 모듈에 공개할 subset 목록
    + imports : 의존성을 갖는 외부 모듈 (외부 모듈에서 export class들을 모듈 내부의 템플릿에서 사용하는 경우)
    + providers : service 생성자 목록 (내외부 모듈의 클래스에서 injection 받아서 사용할 클래스들)
    + bootstrap : root component class 지정 (root module 에서만 사용하며, 관례적으로 AppComponent 이름을 갖는다.)

- 모듈 정의 예제
```js
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
@NgModule({
  imports:      [ BrowserModule ],
  providers:    [ Logger ],
  declarations: [ AppComponent ],
  exports:      [ AppComponent ],   // 예제를 위한 코드이며, 실제로는 root component를 export 할 필요가 없음!!
  bootstrap:    [ AppComponent ]
})
export class AppModule { }
```

- Angular 앱 실행(bootstrapping) 예제
```js
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';

platformBrowserDynamic().bootstrapModule(AppModule);
```

### Angular modules vs. JavaScript modules
- 전혀 다른 개념으로 혼동하지 말자!!

### Angular libraries
- Agnular는 복수의 javascript module(라이브러리)로 구성되어 있으며, 각각의 모듈(라이브러리)명은 "@angular" 로 시작한다.

![](https://angular.io/resources/images/devguide/architecture/library-module.png)

> It's easy to confuse the two systems because they share the common vocabulary of "imports" and "exports". Hang in there. The confusion yields to clarity with time and experience.


## Components
- angular1 에서 Controller 와 템플릿을 갖는 Directive를 합친 개념으로 생각하면됨
- Component 클래스의 멤버 변수 및 메소드를 이용하여 view(template)와 소통함
- Angular는 사용자의 action에 의해 Component를 생성/수정/삭제 하며, component의 lifecycle 혹을 이용하여 적절한 처리를 할 수 있다. (ex> ngOnInit() )

## Templates
- component의 뷰를 companion(동반자?) template과 함께 정의할 수 있다.
- 템플릿은 html 포맷이며, coponent를 어떻게 렌더링할지 정의한다.
    + 기본 html 문법 이외에 별도의 Angular template 문법을 제공함
```html
<h2>Hero List</h2>
<p><i>Pick a hero from the list</i></p>
<ul>
  <li *ngFor="let hero of heroes" (click)="selectHero(hero)">
    {{hero.name}}
  </li>
</ul>
<hero-detail *ngIf="selectedHero" [hero]="selectedHero"></hero-detail>
```

> <hero-detail> 태그는 angular component를 표현하는 custom element다.<br>
> 템플릿에는 컴포넌트를 포함할 수 있으며, 컴포넌트는 계정 구조를 갖는다.<br>
![](https://angular.io/resources/images/devguide/architecture/component-tree.png)

## Metadata
- 메타데이터는 angular가 클래스를 어떻게 처리할지를 정의한다.
- typescript에서는 데코레이터를 이용하여 메타데이터를 추가한다.
- @Coponent 데코레이터를 이용하여 component 클래스에 메타데이터를 정의하는 예제
```js
@Component({
  moduleId: module.id,
  selector:    'hero-list',
  templateUrl: 'hero-list.component.html', // template url
  providers:  [ HeroService ]
})
export class HeroListComponent implements OnInit {
/* . . . */
}
```
- Component의 메타데이터
    + moduleId:  sets the source of the base address (module.id) for module-relative URLs such as the templateUrl (일반적으로 잘 사용하지 않는 듯!)
    + selector : component를 template에서 사용하는 방식을 css selector로 정의함. (component는 주로 element name selector를 사용함)
    + templateUrl: 템플릿 url
    + providers : 컴포넌트에서 사용하는 서비스 클래스들의 dependency injection provider 목록 (일반적으로 component가 속한 module에 추가해서 사용하며, component 에서 직접 정의하지는 않는다.)
- Angular에는 @Module, @Directive, @Injectable, @Input, @Output 등등 여러 데코레이터가 존재한다.

## Data binding
![](https://angular.io/resources/images/devguide/architecture/databinding.png)
- Angular는 컴포넌트와 템플릿간의 상호작용을 위해 data binding을 지원한다.
- Angular는 단방향, 양방향 data binding을 모두 제공한다.
- Data binding 이미지 : https://angular.io/resources/images/devguide/architecture/databinding.png
- Angular는 단일 javascript event cycle당 한번씩 모든 데이터 바인딩을 처리한다. (root 에서 말단 component까지)
- 데이터 바인딩은 템플릿과 컴포넌트간의 상호작용을 하게 하는 중요한 역할을 한다.

![](https://angular.io/resources/images/devguide/architecture/component-databinding.png)

- 또한 부모 컴포넌트와 자식 컴포넌트간의 상호작용에도 중요한 요소이다.
![](https://angular.io/resources/images/devguide/architecture/parent-child-binding.png)

## Directives
- 디렉티브는 @Directive 데코레이터를 이용하여 메타데이터를 적용한 클래스다.
- @Component 데코레이터는 @Directive 데코레이터를 확정하였으며, Component는 기술적으로는 Directive의 일종이다. (angular1에서 템플릿을 갖지 않는 디렉티브와 유사함!)
- 디렉티브는 크게 structural 디렉티브와 attribute 디렉티브로 나뉜다.
    + structural 디렉티브는 DOM에 element를 추가/삭제등을 통해 layout을 변경한다.
    + attribute 디렉티브는 특정 element의 모양을 변경하거나, 추가적은 기능을 제공한다.

## Services
- 서비스는 특정 도메인에 대한 서비스 로직 및 유틸성 API를 갖으며, angular에 의해 DI가 가능한 클래스들을 의미한다?
- 서비스는 어느곳이든 injection 가능하다.
- component는 가능한 단순하게 유지해야하며, 데이터를 CRUD 하기 위해 서버와 연동하거나, 로깅, validation 등의 로직은 service 클래스로 delegation 하는게 좋다.
- angular는 DI를 이용해서 위의 원칙을 쉽게 따를 수 있게 도와준다.

# Dependency injection

![](https://angular.io/resources/images/devguide/architecture/dependency-injection.png)

- 설정에 따른 객체간의 의존성을 분석을 분석하여, 객체의 생성 및 관리를 알아서 제공하는 거시기다.
- 주로 클래스 생성자 함수를 이용하여 서비스객체에 대한 의존관계를 정의한다.
- 모듈과 Component에 providers를 등록할 수 있다.
    + Component에 providers를 등록하며, Component 인스턴스가 생성될때 마다, service 인스턴스도 매번 생성되어 진다.
![](https://angular.io/resources/images/devguide/architecture/injector-injects.png)
- DI 관련해서 기억해야할 포인트
    + Dependency injection은 Angular framework에 포함되어 있으며, 어디서든 이용할 수 있다.
    + Angular는 Injector에 providers를 등록한다.
    + 각각의 provider는 서비스 인스턴스를 생성하기 위한 레시피다.
    + The injector is the main mechanism.
        * injector는 provider를 통해 서비스 인스턴스를 생성한다.
        * injector는 직접 생성한 서비스 인스턴스들의 container를 관리한다.
