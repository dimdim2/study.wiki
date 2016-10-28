# Angular Modules
- Angular Modules help organize an application into cohesive blocks of functionality.
- Angular Module은 @NgModule 데코레이터로 데코레이션된 클래스임
- @NgModuel 데코레이터는 모듈 코드를 어떻게 컴파일하고 동작하게 할지를 결정하는 메타 데이터를 전달 받는다.

<br>
## Angular Modularity
- Modules are a great way to organize the application and extend it with capabilities from external libraries.
- Many Angular libraries are modules
- Angular modules consolidate components, directives and pipes into cohesive blocks of functionality, each focused on a feature area, application business domain, workflow, or common collection of utilities.
- Modules can be loaded eagerly when the application starts.
  + They can also be lazy loaded asynchronously by the router.

### AppModule - the application root module
- 모든 앵귤라 앱은 루트 모듈을 갖고 있으며, 관례상 AppModule 이라는 이름을 갖고, app.module.ts 파일에 작성한다.
```js
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent }  from './app.component';

@NgModule({
  imports: [ BrowserModule ], // 의존성이 있거나 필요한 앵귤라 모듈들을 import 한다.
  declarations: [ AppComponent ], // 모율에서 정의한 컴포넌트 목록
  bootstrap:    [ AppComponent ]  // RootModule에만 있는 값이고, 루트(or bootstrap) 컴포넌트를 지정한다.
})
export class AppModule { }
```
```js
import { Component } from '@angular/core';

@Component({
  selector: 'my-app',
  template: '<h1>{{title}}</h1>',
})
export class AppComponent {
  title = 'Minimal NgModule';
}
```
- BrowserModule은 브라우저에서 동작하는 앱에서는 꼭 import 해야 한다.
  + BrowserModule에는 핵심적인 application service provider가 등록되어 있으며, NgIf, NgFor와 같이 컴포넌트 템플릿에서 사용할 기본적인 디렉티브를 포함하고 있다.

<br>
## Bootstrapping in main.ts
- We launch the application by bootstrapping the AppModule in the main.ts file.
- Angular offers a variety of bootstrapping options, targeting multiple platforms.
- main.ts 파일은 앱의 변경 및 진화와는 상관없이 항상 동일한 코드를 유지할 수 있도록 작성해야한다.
  + 다시 말하면 main.ts 파일에는 최소한의 bootstrapping 코드만 작성해라.

### Dynamic bootstrapping with the Just-in-time (JiT) compiler
- 런타임 환경(브라우저)에서 template을 컴파일하는 예제 (초기 페이지 렌더링 속도가 느림)
```js
// The browser platform with a compiler
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

// The app module
import { AppModule } from './app.module';

// Compile and launch the module
platformBrowserDynamic().bootstrapModule(AppModule);
```

### Static bootstrapping with the Ahead-Of-time (AoT) compiler
- AOT를 이용하여 템플릿을 미리 컴파일하는 예제 (초기 페이지 렌더링 속도가 빠름)
```js
// The browser platform without a compiler
import { platformBrowser } from '@angular/platform-browser';

// The app module factory produced by the static offline compiler
import { AppModuleNgFactory } from './app.module.ngfactory';

// Launch with the app module factory.
platformBrowser().bootstrapModuleFactory(AppModuleNgFactory);
```

> JIT 와 AOT 컴파일러 모두 AppModuleNgFactory 클래스를 AppModule 클래스로 부터 생성한다. 다만 생성시점이 런타임 이냐 아니면 사전에 컴파일에서 만드느냐의 차이다.

<br>
## Declare directives and components
- 본문내용 참고: https://angular.io/docs/ts/latest/guide/ngmodule.html#!#declarations

<br>
## Service Providers
- 모듈은 컴포넌트들이 공통적으로 사용할 서비스를 제공하기에 좋은 방법이다.
- 모듈은 앱의 최상위 인젝터에 provider를 추가한다.
  + 따라서 모듈에 추가한 provider는 어디에서든 인젝션 받아서 사용할 수 있다.
- UserService에 대한 provider를 모듈에 추가한 후에 사용하는 예제
  + 본문내용 참고: https://angular.io/docs/ts/latest/guide/ngmodule.html#!#providers

<br>
## Import supporting modules
- 앵귤라 모듈이 다른 모듈을 import 하는 이유에 대한 설명
```html
<p *ngIf="user">
  <i>Welcome, {{user}}</i>
<p>
```
- 위 예제에서 NgIf 디렉티브를 모듈에 추가하지 않아도 사용할 수 있는 이유는 AppModule에서 BrowserModule을 import 했기 때문임!
- 특정 모듈을 import 하면, 해당 모듈이 export하는 Component, Pipe, Directive들을 템플릿들을 사용할 수 있다.

> NgIf 와 같은 디렉티브들은 실제로는 CommonModule에 정의되어 있다. <br>
> BrowserModule은 단지 CommonModule을 import한 후에 re-export 한다. <br>
>  - 참고: https://angular.io/docs/ts/latest/cookbook/ngmodule-faq.html#!#q-re-export

### Add the ContactComponent
- 본문예제 참고: https://angular.io/docs/ts/latest/guide/ngmodule.html#!#imports
- 연락처 기능과 연관된 파일들은 contact 디렉토리에 잘성하는게 코드 관리에 편하다.

> - 앵귤라 Form 컴포넌트들은 template-driven form 스타일 혹은 reactive form 스타일로 작성한다. <br>
>  + template-driven form : https://angular.io/docs/ts/latest/guide/forms.html <br>
>  + reactive form : https://angular.io/docs/ts/latest/cookbook/dynamic-form.html

### Import the FormsModule
- ContactComponent에서 NgModel 디렉티브를 사용하기 위해서 FormsModule을 AppModule에 import 한다.
```js

imports: [ BrowserModule, FormsModule ],
```

> NgModel 혹은 Form과 관련된 디렉티브들을 AppModule의 declarations에 추가하지 말아라! (Never!!)<br>
> 디렉티브, 파이프, 컴포넌트들은 오직 하나의 모듈에만 속해 있어야한다.

### Declare the contact component, directive and pipe
- 위에서 추가한 뷰클래스들을 AppModule의 declarations 에 추가해라.
```js
declarations: [
  AppComponent,
  HighlightDirective,
  TitleComponent,

  AwesomePipe,
  ContactComponent,
  ContactHighlightDirective // 요걸 위해서 es6 import 문에서 별칭을 이용해야 한다. (아래의 예제 참고)
],
```
- 연락처용 HighlightDirective 와 처음에 추가한 HighlightDirective의 이름이 쫑나는 관계로 아래와 같이 처리해야한다.
  + 추후 feature module을 이용해서 좀 더 나이스하게 해결할 예정!
```js
import { HighlightDirective as ContactHighlightDirective } from './contact/highlight.directive';
```

### Provide the ContactService
- ContactService 를 단일 인스턴스로 모든 컴포넌트에서 공유하기 위해 AppModule의 provider에 추가한다.
```js
providers: [ ContactService, UserService ],
```

> Application-scoped Providers<br>
> ContactService provider는 앵귤라 모듈에 등록되었기 때문에 앱의 root injector에 등록?되었고, application-scoped 이다. <br>
> 앵귤라 모듈은 컴포넌트와는 다르게 별도의 injector를 갖고 있지 않는다.<br>
> 이건 의도된 동작이며, 앵귤라 모듈은 주로 앱의 기능을 확장하고, 리치하게 만들기 위해 설계되었다.<br>
> Service scoping is rarely a problem in practice. Non-contact components can't inject the ContactService by accident. To inject ContactService, you must first import its type. Only Contact components should import the ContactService type.
> 참고: https://angular.io/docs/ts/latest/cookbook/ngmodule-faq.html#!#q-component-scoped-providers

### Run the app
- 본문 참고

<br>
## Resolve directive conflicts
- selector가 동일한 두개의 HighlightDirective로 인한 충돌 이슈!
- 동일한 selector를 갖는 서로 다른 클래스로 만들어진 두개의 디렉티브가 declarations에 추가 되며, 두개 모두 활성화 되고 추가된 순서대로 순차적으로 동작한다.
- 동일한 클래스의 디렉티브가 중복으로 declarations 추가된 경우, 앵귤라가 알아서 중복을 제거한다.
- 동일한 tag selector를 갖는 서로 다른 두개의 컴포넌트가 존재하는 경우, 에러가 발생한다.
  + 동일한 DOM 위치에 서로 다른 두개의 컴포넌트를 추가할수 없음.
- feature 모듈을 이용하여 디렉티브 혹은 컴포넌트간의 충돌을 막을 수 있다.

<br>
## Feature Modules
- 앱이 커져감에 따라 아래와 아래와 같은 이슈들이 발생한다.
  + The root AppModule grows larger with each new application class and shows no signs of stopping.
  + We have conflicting directives. The HighlightDirective in contact is re-coloring the work done by the HighlightDirective declared in AppModule. And it's coloring the application title text when it should only color the ContactComponent.
  + The app lacks clear boundaries between contact functionality and other application features. That lack of clarity makes it harder to assign development responsibilities to different teams.

### Feature Module
- feature 모듈도 RootModule과 유사하게 @NgModule 데코레이터에 의해 꾸며진 클래스이다.
- root 모듈과 feature 모듈은 동일한 execution context를 갖는다.
  + 동일한 인젝터를 공유 하며, 이는 특정 모듈에 추가된 서비스(provider)는 다른 모듈에서도 사용할 수 있음을 의미함
- root 모듈과의 차이점
  + root 모듈은 app을 구동하기 위한 용도이며, feature 모듈은 앱에 기능을 추가하기 위한 용도이다.
  + feature 모듈은 다른 모듈로 부터 구현 부분을 숨길 수 있다. (declarations 목록 중에 exports 에 추가되지 않은 것들은 타모듈에서 사용 불가능함.)

### Make Contact a feature module
- 1. Create the ContactModule in the app/contact folder.
- 2. Move the contact material from AppModule to ContactModule.
- 3. Replace the imported BrowserModule with CommonModule.
- 4. Import the ContactModule into the AppModule.

#### Add the ContactModule
```js
import { NgModule }           from '@angular/core';
import { CommonModule }       from '@angular/common';
import { FormsModule }        from '@angular/forms';
import { AwesomePipe }        from './awesome.pipe';
import { ContactComponent }   from './contact.component';
import { ContactService }     from './contact.service';
import { HighlightDirective } from './highlight.directive';

@NgModule({
  imports:      [ CommonModule, FormsModule ],
  declarations: [ ContactComponent, HighlightDirective, AwesomePipe ], // 모듈 내부에서 정의한 컴포넌트, 파이프, 디렉티브 목록
  exports:      [ ContactComponent ], // 외부 모듈에 공개할 컴포넌트, 파이프, 디렉티브 목록  (나머지는 외부 모듈에서 사용 불가!!)
  providers:    [ ContactService ]
})
export class ContactModule { }
```

> Modules do not inherit access to the components, directives or pipes that are declared in other modules. <br>
> AppModule이 imports 목록에 추가한 모듈들과 상관없이 ContactModule에 ContactModule, FormsModule 을 import 해야만, NgModel, NgIf 같은 디렉티브를 사용할 수 있다.

#### Refactor the AppModule
- ContactModule을 import 한 후에 ContactModule로 분리한 것들을 제거
```js
import { NgModule }           from '@angular/core';
import { BrowserModule }      from '@angular/platform-browser';
/* App Root */
import { AppComponent }       from './app.component';
import { HighlightDirective } from './highlight.directive';
import { TitleComponent }     from './title.component';
import { UserService }        from './user.service';
/* Contact Imports */
import { ContactModule }      from './contact/contact.module';

@NgModule({
  imports:      [ BrowserModule, ContactModule ],
  declarations: [ AppComponent, HighlightDirective, TitleComponent ],
  providers:    [ UserService ],
  bootstrap:    [ AppComponent ],
})
export class AppModule { }
```

#### Improvements
- 본문참고 : https://angular.io/docs/ts/latest/guide/ngmodule.html#!#feature-modules

<br>
## Lazy loading modules with the Router
- 예제 구성에 대해서 생각해볼 점
  + The app has three feature modules: Contact, Hero, and Crisis.
  + The Angular router helps users navigate among these modules.
  + The ContactComponent is the default destination when the app starts.
  + The ContactModule continues to be "eagerly" loaded when the application starts.
  + HeroModule and the CrisisModule are lazy loaded.
- 본문 예제 참고: https://angular.io/docs/ts/latest/guide/ngmodule.html#!#feature-modules

### App routing
- 본문 예제 참고
> A lazy loaded module location is a string, not a type. In this app, the string identifies both the module file and the module class, the latter separated from the former by a #.

### RouterModule.forRoot
- forRoot 메소드는 RouterModule의 정적 클래스 메소드이다.
  + 라우팅 설정값을 전달 받아 ModuleWithProviders 객체를 생성하여 리턴함 (Module을 동적으로 생성하고, 동적으로 생성된 모듈에는 라우팅설정에 맞는 Router 서비스에 대한 provider가 등록됨)
```js
@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule] // RouterModule의 디렉티브 사용을 위한 re-export
})
export class AppRoutingModule {}
```
> RouterModule.forRoot 메소드는 feature 라우팅 모듈에서는 사용하면 안됨! (대신 RouterModule.forChild 사용)

- AppModule의 imports 메타데이터에 라우팅 모듈 추가
```js
imports:      [
  BrowserModule,
  ContactModule,
  AppRoutingModule // 라우팅 모듈 추가
],
```

### Routing to a feature module
```js
@NgModule({
  imports: [RouterModule.forChild([
    { path: 'contact', component: ContactComponent }
  ])],
  exports: [RouterModule]
})
export class ContactRoutingModule {}
```

> Always call RouterModule.forChild in a feature routing module.

> forRoot and forChild are conventional names for methods that deliver different import values to root and feature modules. Angular doesn't recognize them but Angular developers do.

- ContactModule 수정
  + ContactRoutingModule을 imports 에 추가
  + ContactComponent를 export 할 필요가 없음
```js
@NgModule({
  imports:      [ CommonModule, FormsModule, ContactRoutingModule ],
  declarations: [ ContactComponent, HighlightDirective, AwesomePipe ],
  providers:    [ ContactService ]
})
export class ContactModule { }
```

### Lazy loaded routing to a module
- HeroModule은 좀 더 복잡한 케이스이라서 좀 더 살펴보기로 함
  + 특이점 : HeroComponent는 템플릿안에 <router-outlet> 태그를 가지고 있음 (AppComponent처럼 routing host 역할을 함)
- 본문 예제 및 디렉토리 구성 참고
- 앵귤라 라우터 모듈을 이용하여 lazy loaded 모듈을 적용하려면, 모든 자바스크립트 파일(모듈)들을 lazy 하게 로딩해야만 한다.
  + 사실상 모듈 번들링이 불가능함

<br>
## Shared modules
- SharedModule을 만들고, 앱에서 공통으로 사용할 컴포넌트, 디렉티브, 파이프들을 추가해서 공유하자
  + create an app/shared folder
  + move the AwesomePipe and HighlightDirective from app/contact to app/shared.
  + delete the HighlightDirective classes from app/ and app/hero
  + create a SharedModule class to own the shared material
  + update other feature modules to import SharedModule

```js
import { NgModule }            from '@angular/core';
import { CommonModule }        from '@angular/common';
import { FormsModule }         from '@angular/forms';
import { AwesomePipe }         from './awesome.pipe';
import { HighlightDirective }  from './highlight.directive';

@NgModule({
  imports:      [ CommonModule ],
  declarations: [ AwesomePipe, HighlightDirective ],
  exports:      [ AwesomePipe, HighlightDirective,
                  CommonModule, FormsModule ] // re-exports the CommonModule and FormsModule
})
export class SharedModule { }
```

### Re-exporting other modules
- SharedModule에서 CommonModule과 FormsModule을 re-exports 하면, SharedModule을 import 하는 모듈들은 추가적으로 CommonModule과 FormsModule을 import 할 필요가 없다.
  + 앱 전반에 공통적으로 import 해야할 모듈들을 SharedModule에서 re-exports 하면 편한다.

### Why TitleComponent isn't shared
- TitleComponent는 오직 AppComponent에서만 사용하는 놈이라 SharedModule에 추가하지 않음 (공유하는 것들만 추가하는 걸루...)

### Why UserService isn't shared
- 많은 컴포넌트들이 동일한 서비스 인스턴스를 공유하는 것은 Angular dependency injection 의지한다. (not the module system!)
- UserSerivce는 여러 컴포넌트에서 동일한 인스턴스를 공유 한다.
- SharedModule에 UserSerivce 프로바이더를 추가하면 실질적인 위험성이 존재한다.

> Do not specify app-wide singleton providers in a shared module. A lazy loaded module that imports that shared module will make its own copy of the service.

<br>
## The Core module
- SharedModule로 분리할 수 없는 서비스와 RootModule 에서만 사용하는 뷰클래스들을 분리하기 위한 feature 모듈?
- CoreModule은 Root 모듈인 AppModule 에서만 imports 해서 사용해야만 함!

- CoreModule 추가
```js
import { ModuleWithProviders, NgModule, Optional, SkipSelf } from '@angular/core';
import { CommonModule }      from '@angular/common';
import { TitleComponent }    from './title.component';
import { UserService }       from './user.service';

@NgModule({
  imports:      [ CommonModule ],
  declarations: [ TitleComponent ],
  exports:      [ TitleComponent ],
  providers:    [ UserService ]
})
export class CoreModule {
}
```

- 모듈에 providers를 추가하면, Root 인젝터에 등록되며 앱 전반에서 공유해서 사용할 수 있다. 이는 로딩 방법(eagerly or lazily)과는 상관없이 동일하게 동작한다.

> Why bother? <br>
> 간략하게 설명하면... CoreModule은 AppModule 코드를 간소하게 유지 할수 있도록 돕고, 앱 전반에서 공유해야할 서비스들을 쉽게 관리할 수 있도록 도와준다.

<br>
## Cleanup
- 코드 정리

### A trimmer AppModule
### A trimmer ContactModule
- 본문 내용 참고

<br>
## Configure core services with CoreModule.forRoot
- 정적 forRoot 메소드는 관례적으로 서비스 설정값을 전달 받아서 ModuleWithProviders 객체를 리턴한다.
  + ngModule - the CoreModule class
  + providers - the configured providers

> Angular accumulates all imported providers before appending the items listed in @NgModule.providers. This sequence ensures that whatever we add explicitly to the AppModule providers takes precedence over the providers of imported modules.

- UserService 컴포넌트 생성자 코드
```js
constructor(@Optional() config: UserServiceConfig) {
  if (config) { this._userName = config.userName; }
}
```

- CoreModule forRoot 메소드 코드
```js
static forRoot(config: UserServiceConfig): ModuleWithProviders {
  return {
    ngModule: CoreModule,
    providers: [
      {provide: UserServiceConfig, useValue: config }
    ]
  };
}
```
- AppModule 예제 코드
```js
imports: [
  BrowserModule,
  ContactModule,
  CoreModule.forRoot({userName: 'Miss Marple'}), // forRoot 메소드 사용예
  AppRoutingModule
],
```

- The app displays "Miss Marple" as the user instead of the default "Sherlock Holmes".

> Call forRoot only in the root application module, AppModule. Calling it in any other module, particularly in a lazy loaded module, is contrary to the intent and is likely to produce a runtime error.

<br>
## Prevent reimport of the CoreModule
- CoreModule을 feature 모듈에 import 하지 못하게 방지하는 코드 (런타임 에러를 발생시킴)
```js
// CoreModule 생성자 코드
constructor (@Optional() @SkipSelf() parentModule: CoreModule) {
  if (parentModule) {
    throw new Error(
      'CoreModule is already loaded. Import it in the AppModule only');
  }
}
```
- @SkipSelf 데코레이터는 계층 구조의 인젝터에서 CoreModule의?? Injector가 아닌 조상 인젝터에서 의존성을 찾도록 명시한다.
  + Module은 인젝터를 소유 하지 않고, Root Injector를 사용한다고 하였는데???
  + 라우터에 의해서 Lazy 로딩된 Module은 별도의 인젝터를 생성함
     * 참고 : https://angular.io/docs/ts/latest/cookbook/ngmodule-faq.html#!#q-lazy-loaded-module-provider-visibility

- Root 인젝터에서 CoreModule을 생성하는 경우 조상이 없기 때문에 찾을 수 없을 것이고, @Optional 데코레이터에 의해 인젝터가 의존성을 찾지 못해도 문제 없이 동작한다.
- 그 반대의 경우는 CoreModule을 Root 인젝터에서 찾아서 의존성을 주입할 것이고, parentModule 값이 null 아니라서 에러를...

### Frequently Asked Questions
- 모둘과 관련하여 추가적인 사항은 아래의 자료 참고
  + https://angular.io/docs/ts/latest/cookbook/ngmodule-faq.html
