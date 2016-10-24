# Forms
- build an Angular form with a component and template
- two-way data bind with [(ngModel)] syntax for reading and writing values to input controls
- track the change state and validity of form controls using ngModel in combination with a form
- provide strong visual feedback using special CSS classes that track the state of the controls
- display validation errors to users and enable/disable form controls
- use template reference variables for sharing information among HTML elements

## Template-Driven Forms
- 앵귤라 템플릿 문법과 form-specific 한 디렉티브를 이용하여 폼을 만드는 것을 말하는 건가??
  + 다른 대안으로 "_Dynamic Forms_" 이라는게 있다.

## Setup
- https://github.com/angular/quickstart/blob/master/README.md

## Create the Hero Model Class
- 타입스크립트 컴파일러는 각각의 public 생성자 파라미터를 동명의 public 멤버변수로 만들고 전달받은 파라미터값을 멤버변수에 할당해준다.
```js
export class Hero {
  constructor(
    public id: number,
    public name: string,
    public power: string,
    public alterEgo?: string  // 변수 뒤에 '?'는 optional 값임을 명시함 (typescript 문법)
  ) {  }
}

// Hero 객체 생성 및 사용 예제
let myHero =  new Hero(42, 'SkyDog',
                       'Fetch any object at any distance',
                       'Leslie Rollover');
console.log('My hero is called ' + myHero.name); // "My hero is called SkyDog"
```

## Create a Form component
- Angular form은 두개 파트로 만들어 진다.
  + Angular template과 그걸 템플릿 및 데이터와 사용자의 인터랙션을 관리하는 컴포넌트

## Revise the app.module.ts
```js
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule }   from '@angular/forms';
import { AppComponent }  from './app.component';
import { HeroFormComponent } from './hero-form.component';
@NgModule({
  imports: [
    BrowserModule,
    FormsModule
  ],
  declarations: [
    AppComponent,
    HeroFormComponent
  ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```

## Revise the app.component.ts
```js
import { Component } from '@angular/core';
@Component({
  selector: 'my-app',
  template: '<hero-form></hero-form>'
})
export class AppComponent { }
```

## Create an initial HTML Form Template
```html
<div class="container">
    <h1>Hero Form</h1>
    <form>
      <div class="form-group">
        <label for="name">Name</label>
        <input type="text" class="form-control" id="name" required>
      </div>
      <div class="form-group">
        <label for="alterEgo">Alter Ego</label>
        <input type="text" class="form-control" id="alterEgo">
      </div>
      <button type="submit" class="btn btn-default">Submit</button>
    </form>
</div>
```

## Add Powers with \*ngFor
```html
<!-- Add the following HTML immediately below the Alter Ego group. -->
<div class="form-group">
  <label for="power">Hero Power</label>
  <select class="form-control" id="power" required>
    <option *ngFor="let p of powers" [value]="p">{{p}}</option>
  </select>
</div>
```

## Two-way data binding with ngModel
- [(ngModel)] 디렉티브를 이용하여 컴포넌트의 프로퍼티를 템플릿의 input form 바인딩하자
- _form_ 과 _[(ngModel)]_ 디렉티브를 같이 사용하는 경우 _input_ 태그에 _name_ 어트리뷰트를 추가해야 한다.
> _Angular_ 내부적으로 _FromControls_를 생성하고, _<form>_ 태그에 _NgForm_ 디렉티브를 등록한다.
```html
<!-- hero-form.component.html 파일 -->
{{diagnostic}}
<div class="form-group">
  <label for="name">Name</label>
  <input type="text" class="form-control" id="name"
         required
         [(ngModel)]="model.name" name="name">
</div>
<div class="form-group">
  <label for="alterEgo">Alter Ego</label>
  <input type="text"  class="form-control" id="alterEgo"
         [(ngModel)]="model.alterEgo" name="alterEgo">
</div>
<div class="form-group">
  <label for="power">Hero Power</label>
  <select class="form-control"  id="power"
          required
          [(ngModel)]="model.power" name="power">
    <option *ngFor="let p of powers" [value]="p">{{p}}</option>
  </select>
</div>
```

### Inside [(ngModel)]
- 바인딩 문법에서 [()] 구두법은 어떤 동작을 하는지 대한 좋은 단서이다.
- [] 프로퍼티 바인딩과 () 이벤트 바인딩을 합친 모습에서 볼 수 있듯이 양방향 바인딩을 의미한다.
- ([ngModel]) 바인딩을 풀어서 작성하면 아래의 예제와 동일하다.  
  + ngModelChange 는 ngModel 디렉티브의 이벤트 프로퍼티다.
  + When Angular sees a binding target in the form [(x)], it expects the x directive to have an x input property and an xChange output property.
  + We're used to seeing an $event object coming from a DOM event. The ngModelChange property doesn't produce a DOM event; it's an Angular EventEmitter property that returns the input box value when it fires — which is precisely what we should assign to the model's name property.
```html
<input type="text" class="form-control" id="name"
       required
       [ngModel]="model.name" name="name"
       (ngModelChange)="model.name = $event" >
```

## Track change-state and validity with ngModel
- form 안에 ngModel 디렉티브는 양방향 바인딩 이외에 추가적인 것을 제공한다.
  + tells us if the user touched the control, if the value changed, or if the value became invalid.
- ngModel 과 form 상태에 따른 css class
  | State	| Class if true |	Class if false |
  |Control has been visited	| ng-touched	| ng-untouched |
  |Control's value has changed	| ng-dirty | ng-pristine |
  |Control's value is valid	| ng-valid	| ng-invalid |

```html
<!-- template reference variable을 이용하여 사용자의 인터랙션에 따른 input 태그의 css 클래스 변경사항을 확인하는 예제 -->
<input type="text" class="form-control" id="name"
  required
  [(ngModel)]="model.name" name="name"
  #spy >
<br>TODO: remove this: {{spy.className}}
```

## Add Custom CSS for Visual Feedback
```css
.ng-valid[required], .ng-valid.required  {
  border-left: 5px solid #42A948; /* green */
}

.ng-invalid:not(form)  {
  border-left: 5px solid #a94442; /* red */
}
```

```html
<!-- index.html 파일에 css link 추가 -->
<link rel="stylesheet" href="styles.css">
<link rel="stylesheet" href="forms.css">
```

## Show and Hide Validation Error messages
- _template reference variable_ 을 이용하여 input 태그의 _Agular control_(ngModel) 값을 템플릿에서 사용한다.
```html
<label for="name">Name</label>
<input type="text" class="form-control" id="name"
       required
       [(ngModel)]="model.name" name="name"
       #name="ngModel" >
<div [hidden]="name.valid || name.pristine"
     class="alert alert-danger">
  Name is required
</div>
```
> Why "ngModel"? A directive's _exportAs_ property tells Angular how to link the reference variable to the directive. We set name to ngModel because the _ngModel_ directive's _exportAs_ property happens to be "ngModel".

### Add a hero and reset the form
```html
<button type="button" class="btn btn-default" (click)="newHero()">New Hero</button>
```
```js
newHero() {
  this.model = new Hero(42, '', '');
}
```
- 앵귤라는 hero 멤버변수가 새로운 인스턴스로 변경되는지 혹은 인스턴스의 필드가 변경된 것인지 구분을 못해서, _New Hero_ 버튼을 클릭했을때, validation 메시지가 노출된다.
- 해서 form controls를 reset 할 수 있는 꼼수를 아래의 예제를 통해 설명함
  + \*ngIf 디렉티브를 이용해서 from 태그를 제거 했다가 setTimeout 으로 바로 추가하는 꼼수!
```js
active = true;

  newHero() {
    this.model = new Hero(42, '', '');
    this.active = false;
    setTimeout(() => this.active = true, 0);
  }
```
```html
<form *ngIf="active">
```

## Submit the form with ngSubmit

### The NgForm directive
- 앵귤라는 <form> 태그에 자동으로 NgForm 디렉티브를 attach 한다.
- NgForm 디렉티브는 form 엘리먼트에 추가적인 기능을 제공한다.

```html
<form *ngIf="active" (ngSubmit)="onSubmit()" #heroForm="ngForm">
...
  <button type="submit" class="btn btn-default" [disabled]="!heroForm.form.valid">Submit</button>
</form>
```

## Toggle two form regions (extra credit)
- form을 submit 한 후에 form 을 숨기고, 상세정보를 조회할 수 있는 화면으로 전환하는 예제 (별내용없음)

## Conclusion
- An Angular HTML form template.
- A form component class with a Component decorator.
- The ngSubmit directive for handling the form submission.
- Template reference variables such as #heroForm, #name and #power.
- The [(ngModel)] syntax and a name attribute for two-way data binding, validation and change tracking.
- The reference variable’s valid property on input controls to check if a control is valid and show/hide error messages.
- Controlling the submit button's enabled state by binding to NgForm validity.
- Custom CSS classes that provide visual feedback to users about invalid controls.
