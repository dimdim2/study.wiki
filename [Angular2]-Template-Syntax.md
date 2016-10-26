# Template Syntax

## HTML
- HTML은 Angular template의 언어이다.
- 컴포넌트와 디렉티브를 이용하여 새로운 태그와 속성을 추가하여 HTML을 확장할 수 있다.

<br>
## Interpolation
- template interpolation 기본 사용 예제
```html
<p>My current hero is {{currentHero.firstName}}</p>

<h3>
  <!-- html element의 attribute 에도 사용할 수 있다. -->
  <img src="{{heroImageUrl}}" style="height:30px">
</h3>

<!-- 중괄호 안의 내용은 템플릿 표현식이다. (Angular는 평가하고 평가한 결과를 문자열로 변환한다.) -->
<p>The sum of 1 + 1 is {{1 + 1}}</p>
<!-- 컴포넌트의 메소드 호출도 가능하다. -->
<p>The sum of 1 + 1 is not {{1 + 1 + getVal()}}</p>
```
> Interpolation is a special syntax that Angular converts into a property binding

<br>
## Template expressions
- 템플릿 표현식은 결과값을 갖는다.
- 템플릿 표현식은 interpolation 문법과 property binding 문법에서 사용된다.
- 템플릿 표현식은 자바스크립트 표현식과 비슷하지만 몇가지 제약사항이 있다.
  + 할당 연산자 사용이 불가능하다. (=, +=, -=, ...)
  + new 연산자 사용이 불가능하다.
  + "chaining expressions with ; or ," 사용이 불가능하다.
  + ++, -- 연산자 사용이 불가능하다.
  + Bit 연산자 사용이 불가능하다.
- '|', '?' 연산자는 템플릿 표현식에서 다른 용도로 사용된다.

### Expression context
- 템플릿 표현식은 global namespace에 접근이 불가하다.
- 템플릿 표현식의 context는 일반적으로 컴포넌트 객체이며, 추가적으로 Template reference variable이 포함된다.

### Expression guidelines
- 템플릿 표현식은 어플리케이션의 상태를 변경해서는 안된다.
- 템플릿 표현식은 빨라야 한다. (자주 실행되니까)
- 템플릿 표현식은 단순해야 한다. 복잡한 연산이나 비지니스 로직은 컴포넌트에 처리해라
- 멱등성 : 표현식이 의존하는 값이 변경되지 않는한 항상 표현식의 값이 동일해야 한다.

<br>
## Template statements
- Template statement는 이벤트 바인딩에서 사용된다.
- Template statement는 side effect를 유발한다. (상태값 변경)
- 템플릿 표현식처럼 Template statement도 자바스크립트와 유사하다.
  + 템플릿 표현식과는 다르게 기본할당(=) 연산자와 chaining expressions (with ; or ,) 을 지원한다.

### Statement context
- 템플릿 표현식과 유사하며, 추가적으로 이벤트 바인딩에서 $event 변수에 대한 접근이 가능하다.

### Statement guidelines
- Template statement를 너무 복잡하게 작성하지 말아라. 복잡한 로직은 컴포넌트 메소드로 정의해라

<br>
## Binding syntax: An overview
- 데이터 바인딩은 어플리케이션의 데이터를 사용자에게 보여주기 위한 메카니즘이다.
- https://angular.io/docs/ts/latest/guide/template-syntax.html#!#binding-syntax 표 참고

### A new mental model
- 앵귤라 템플릿은 단순히 HTML을 확장한 것이 아니다??
- 블라블라...
- 데이터 바인딩은 엘리먼트의 어트리뷰트가 아닌 DOM 객체의 프로퍼티 값을 설정하는 것이다.

> HTML attribute vs. DOM property <br>
> - 어트리뷰트는 HTML에 의해 정의되었다. 프로퍼티는 DOM에 의해 정의되었다. <br>
>   + 일부 HTML 어트리뷰트들은 프로퍼티와 1:1로 대응된다. ex> id<br>
>   + 일부 HTML 어트리뷰트들은 대응되는 프로퍼티가 존재하지 않는다. ex> colspan<br>
>   + 어떤 DOM 프로퍼티는 대응되는 어트리뷰트가 존재하지 않는다. ex> textContent<br>
>   + 많은 HTML 어트리뷰트들은 속성에 맵핑된다. 하지만 ... 이름이나 데이터구조가 다를 수 있다??
> - 어트리뷰트들은 DOM 속성을 설정하고 끝이다. 프로퍼티 값은 변경할 수 있다. 어트리뷰트 값은 그렇지 않다.
>   + <input type="text" value="Bob"> 의 value 어트리뷰트는 value 프로퍼티 값을 설정한다. 그리고 사용자가 값을 수정하면, DOM 프로퍼티는 변경된다. 하지만 엘리먼트의 attribute 값은 변하지 않는다. (input.getAttribute('value') // returns "Bob")
> - HTML 어트리뷰트와 DOM 프로퍼티는 다르다. 동일한 이름일지라도...

- 템플릿 바인딩은 프로퍼티와 이벤트와 같이 동작한다. 어트리뷰트가 아니다!!
> 앵귤라에서 어트리뷰트는 단지 엘리먼트와 디렉티브의 상태를 초기화 하는 용도로만 사용된다.

### Binding targets
- 본문 표 참조

<br>
## Property binding
- 템플릿 표현식 값을 DOM 엘리먼트의 프로퍼티로 설정하기 위해 프로퍼티 바인딩을 사용한다.
```html
<!-- property of DOM element -->
<img [src]="heroImageUrl">
<button [disabled]="isUnchanged">Cancel is disabled</button>

<!-- property of directive -->
<div [ngClass]="classes">[ngClass] binding to the classes property</div>

<!-- model property of component -->
<hero-detail [hero]="currentHero"></hero-detail>
```

### One-way in
- 프로퍼티 바인딩은 단방향이다. (컴포넌트의 데이터를 타겟 엘리먼트의 프로퍼티로 바인딩한다.)

### Binding target
```html
<img [src]="heroImageUrl">
<!-- 위 코드는 아래와 동일하게 동작한다. -->
<img bind-src="heroImageUrl">
```
> 디렉티브 혹은 엘리먼트에 매칭되는 프로퍼티가 없으면 “unknown directive” 에러가 발생한다.

### Avoid side effects
- 그러하다.

### Return the proper type
- 적절한 타입의 값을 바인딩 해라.

### Remember the brackets
- 프로퍼티 바인딩에서 대괄호는 따움표 사이의 문장이 템플릿 표현식임을 나타낸다. 만약 대괄호를 빼먹으면 단순 문자열 상수를 할당하게 된다.
```html
<!-- ERROR: HeroDetailComponent.hero expects a
     Hero object, not the string "currentHero" -->
  <hero-detail hero="currentHero"></hero-detail>
```

### One-time string initialization
- 다음과 같은 경우 대괄호를 생략할 수 있다.
  + 타겟 프로퍼티의 타입이 문자열이고,
  + 문자열이 템플릿에 구워질수 있는 고정된 값이고,
  + 초기 값이 변하지 않는다면...
```html
<hero-detail prefix="You are my" [hero]="currentHero"></hero-detail>
```

### Property binding or interpolation?
- 프로퍼티 바인딩을 사용할 것인가? 아니면 interpolation을 사용할 것인가? 그것이 문제로다???
```html
<p><img src="{{heroImageUrl}}"> is the <i>interpolated</i> image.</p>
<p><img [src]="heroImageUrl"> is the <i>property bound</i> image.</p>

<p><span>"{{title}}" is the <i>interpolated</i> title.</span></p>
<p>"<span [innerHTML]="title"></span>" is the <i>property bound</i> title.</p>
```
- 사실 앵귤라는 interpolation을 그에 대응되는 프로퍼티 바인딩으로 변환해서 렌더링 한다.
- 편한데로 일관되게 사용하면 된다.


### CONTENT SECURITY
- 앵귤라 템플릿에 script 태그를 주입할 수 없다. (앵귤라가 escape 처리함!)

<br>
## Attribute, Class, and Style Bindings

### Attribute Binding
- 어트리뷰트 바인딩은 엘리먼트의 프로퍼티 바인딩이 불가능한 경우에만 사용해야만 한다.
  + aria, svg, table span 과 같이 attribute에 해당하는 DOM 프로퍼티가 존재하지 않는 경우

- 아래의 예제는 Template parse error를 방생시킨다.
  + interpolation 과 property binding은 오직 프로퍼티에만 값을 설정할 수 있다. (사실 두개는 같은거임)
```html
<tr><td colspan="{{1 + 1}}">Three-Four</td></tr>
```

- 어트리뷰트 바인딩 예제
  + 사실 DOM 엘리먼트 객체의 attr 프로퍼티를 이용한 방식임
```html
<table border=1>
  <!--  expression calculates colspan=2 -->
  <tr><td [attr.colspan]="1 + 1">One-Two</td></tr>
  <!-- ERROR: There is no `colspan` property to set!
    <tr><td colspan="{{1 + 1}}">Three-Four</td></tr>
  -->
  <tr><td>Five</td><td>Six</td></tr>
</table>

<!-- create and set an aria attribute for assistive technology -->
<button [attr.aria-label]="actionName">{{actionName}} with Aria</button>
```

### Class Binding
- 클래스 바인딩을 이용해서 DOM 엘리먼트의 css 클래스를 추가/삭제할 수 있다.
```html
<!-- reset/override all class names with a binding  -->
<div class="bad curly special"
     [class]="badCurly">Bad curly</div>

 <!-- toggle the "special" class on/off with a property -->
 <div [class.special]="isSpecial">The class binding is special</div>

 <!-- binding to `class.special` trumps the class attribute -->
 <div class="special"
      [class.special]="!isSpecial">This one is not so special</div>
```
> 복수의 css 클래스를 조작하는 경우 클래스 바인딩보다는 NgClass 디렉티브를 이용하는 것이 더 좋다.

### Style Binding
- 스타일 바인딩을 이용하여 inline style을 설정할 수 있다.
```html
<button [style.color] = "isSpecial ? 'red': 'green'">Red</button>
<button [style.background-color]="canSave ? 'cyan': 'grey'" >Save</button>

<!-- unit extension을 이용하여 단위값을 편하게 설정할 수 있다. -->
<button [style.font-size.em]="isSpecial ? 3 : 1" >Big</button>
<button [style.font-size.%]="!isSpecial ? 150 : 50" >Small</button>
```
> 이 또한 복수의 style을 조작해야 하는 경우 NgStyle 디렉티브를 사용하는 것이 더 좋다.

> 스타일 프로퍼티 이름은 dash-case 와 camelCase 모두 사용가능하다. ([style.font-size] 는 [style.fontSize] 와 같다.)

<br>
## Event binding
- 사용자 액션에 대한 event를 처리하기 위한 문법임 (from an element to a component)
- 이벤트 바인딩 문법은 소괄호로 감싸진 대상 이벤트와 template statement로 구성된다.
```html
<button (click)="onSave()">Save</button>
```

### Target event
```html
<button (click)="onSave()">Save</button>
<!-- 위의 코드는 아래의 코드와 동일하다. (canonical form)-->
<button on-click="onSave()">On Save</button>
```

- 아래와 같이 디렉티브 혹은 컴포넌트의 커스텀 이벤트도 바인딩 할 수 있다.
```html
<!-- `myClick` is an event on the custom `MyClickDirective` -->
<div (myClick)="clickMessage=$event">click with myClick</div>
```

### $event and event handling statements
- 이벤트 바인딩은 $event 라는 이름을 갖는 이벤트 오브젝트를 이용하여 이벤트 정보를 전달한다.
   + 이벤트 바인딩의 template statement에서 사용할 수 있다.
- $event 객체의 형태는 대상 이벤트에 따라 달라지며, 만약 대상 치벤트가 DOM 엘리먼트 이벤트인 경우 DOM 이벤트 객체다.
- 대상 이벤트가 디렉티브의(컴포넌트도 디렉티브임) 커스텀 이벤트인 경우 $event 값은 디렉티브에 의해 결정된다.

### Custom Events with EventEmitter
- 디렉티브는 일반적으로 Angular EventEmitter를 이용하여 custom event를 만든다.
- HeroDetailComponent의 deleteRequest 이벤트 생성 예제
```html
// hero-detail.component.html
<div>
  <img src="{{heroImageUrl}}">
  <span [style.text-decoration]="lineThrough">
    {{prefix}} {{hero?.fullName}}
  </span>
  <button (click)="delete()">Delete</button>
</div>
```
```js
// hero-detail.component.ts
deleteRequest = new EventEmitter<Hero>();

delete() {
  this.deleteRequest.emit(this.hero);
}
```
- HeroDetailComponent의 deleteRequest 이벤트 바인딩 사용 예제
```html
<!-- $event 객체는 hero 객체다. -->
<hero-detail (deleteRequest)="deleteHero($event)" [hero]="currentHero"></hero-detail>
```

### Template statements have side effects
- template statement의 side effect는 단지 괜찮은게 아니라 예상 가능해야 한다??


## Two-way binding
- 양방향 바인딩은 데이터 바인딩 문법과 이벤트 바인딩 문법이 조합된 형태이다.
  + [] + () = ([]) // BANANA IN A BOX
- 양방향 바인딩 정의 예제
```js
import { Component, EventEmitter, Input, Output } from '@angular/core';
@Component({
  selector: 'my-sizer',
  template: `
  <div>
    <button (click)="dec()" title="smaller">-</button>
    <button (click)="inc()" title="bigger">+</button>
    <label [style.font-size.px]="size">FontSize: {{size}}px</label>
  </div>`
})
export class SizerComponent {
  @Input()  size: number;
  @Output() sizeChange = new EventEmitter<number>();
  dec() { this.resize(-1); }
  inc() { this.resize(+1); }
  resize(delta: number) {
    const size = +this.size + delta;
    this.size = Math.min(40, Math.max(8, size));
    this.sizeChange.emit(this.size);
  }
}
```
- 양방향 바인딩 사용 예제
```html
<my-sizer [(size)]="fontSize"></my-sizer>
<div [style.font-size.px]="fontSize">Resizable Text</div>
```
- 양방향 바인딩은 단지 프로퍼티 바인딩과 이벤트 바인딩에 대한 문법 설탕이다.
```html
<my-sizer [size]="fontSize" (sizeChange)="fontSize=$event"></my-sizer>
```

## Two-way binding with NgModel
- NgModel 디렉티브 사용 예제
```html
<input [(ngModel)]="currentHero.firstName">
```
> NgModel 디렉티비는 FormsModule에 정의되어 있다.

- FormsModule import 예제
```js
import { NgModule } from '@angular/core';
import { BrowserModule }  from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { AppComponent } from './app.component';
@NgModule({
  imports: [
    BrowserModule,
    FormsModule
  ],
  declarations: [
    AppComponent
  ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```

### Inside [(ngModel)]
- NgModel 디렉티브를 사용하지 않고 동일한 동작을 직접 구현한 예제
```html
<input [value]="currentHero.firstName"
       (input)="currentHero.firstName=$event.target.value" >
```

- NgModel 디렉티브를 단방향 바인딩만을 이용해서 구현한 예제
```html
<input
  [ngModel]="currentHero.firstName"
  (ngModelChange)="currentHero.firstName=$event">
<!-- 위 예제는 아래와 동일함! -->
<input [(ngModel)]="currentHero.firstName">

<!-- 요런식으로도 사용할 수도 있다. -->
<input
  [ngModel]="currentHero.firstName"
  (ngModelChange)="setUpperCaseFirstName($event)">
```
> NgModel 디렉티브는 Form 엘리먼트에서만 동작한다. (input, textarea, select, ...)

<br>
## Built-in directives
- 앵귤라는 70여가지의 내장 디렉티브를 포함하고 있다.

### NgClass
- 일반적인 예제
```html
<div [ngClass]="{saveable: this.canSave, modified: !this.isUnchanged}">This div is saveable and special</div>
```
- 컴포넌트 메소드를 사용하는 예제
```js
// 컴포넌트 메소드 정의
setClasses() {
  let classes =  {
    saveable: this.canSave,      // true
    modified: !this.isUnchanged, // false
    special: this.isSpecial,     // true
  };
  return classes;
}
```
```html
<!-- 컴포넌트 템플릿 코드 -->
<div [ngClass]="setClasses()">This div is saveable and special</div>
```

### NgStyle
- 이름만 다르고, 사용법은 NgClass 디렉티브와 동일함.

### NgIf

### VISIBILITY AND NGIF ARE NOT THE SAME
- \*ngIf 디렉티브 대신 class/style/프로퍼티(hidden) 바인딩을 이용하여 엘리먼트를 노출 여부를 제어할 수 있다.
```html
<!-- isSpecial is true -->
<div [class.hidden]="!isSpecial">Show with class</div>
<div [class.hidden]="isSpecial">Hide with class</div>

<!-- HeroDetail is in the DOM but hidden -->
<hero-detail [class.hidden]="isSpecial"></hero-detail>

<div [style.display]="isSpecial ? 'block' : 'none'">Show with style</div>
<div [style.display]="isSpecial ? 'none'  : 'block'">Hide with style</div>
```
- 위 예제는 엘리먼트의 노출여부와 상관없이 메모리에 가지고 있는다.
- \*ngIf를 사용하게 되면 엘리먼트를 물리적으로 날려리거나 추가한다.
  + 제거되는 DOM tree가 큰 경우 성능 차이가 발생할 수 있다. (사용자의 액션에 의해 계속적으로 변경되는 경우는 위의 예제가, 단일 변경 이거나 변경될 가능성이 적은 경우에는 \*ngIf가)
  + 일반적으로는 \*ngIf가 좀더 안전하고, 가독성도 더 좋다. (성능 이슈가 발생하면 튜닝을...)

### NgSwitch
```html
<span [ngSwitch]="toeChoice">
  <span *ngSwitchCase="'Eenie'">Eenie</span>
  <span *ngSwitchCase="'Meanie'">Meanie</span>
  <span *ngSwitchCase="'Miney'">Miney</span>
  <span *ngSwitchCase="'Moe'">Moe</span>
  <span *ngSwitchDefault>other</span>
</span>
```
> ngSwitch 디렉티브는 ngSwithchCase 와 ngSwitchDefault 디렉티브와는 다르게 '\*'를 앞에 추가하지 않는다!!

### NgFor
```html
<div *ngFor="let hero of heroes">{{hero.fullName}}</div>

<hero-detail *ngFor="let hero of heroes" [hero]="hero"></hero-detail>
```

> NgFor 디렉티브에 할당된 문자열은 템플릿 표현식이 아니라 microsyntaxt라 불리는 그 무엇이다. <br>
  - "let hero of heroes"
  - hero의 앞부분에 let 키워드는 _template input variable_ 을 생성한다.
    + _template input variable_ 은 _template reference variable_ 이 아니다.

- NGFOR WITH INDEX
  + 명시적으로 microsyntaxt에서 index에 대한 _template input variable_ 을 선언해야지만 사용할 수 있다.
```html
<div *ngFor="let hero of heroes; let i=index">{{i + 1}} - {{hero.fullName}}</div>
```

- NGFORTRACKBY
  + 큰 배열 인스턴스를 새로운 인스턴스로 변경하는 경우 NgFor 디렉티브에서 성능 이슈가 발생 수 있다. (수많은 DOM 객체를 날리고 재생성!)
  + 위와 같은 성능 이슈가 발생하는 경우 tracking 함수를 추가하여 성능을 개선할 수 있다.
```js
// tracking 함수 정의
trackByHeroes(index: number, hero: Hero) { return hero.id; }
```
```html
<!-- tracking 함수 사용 에제 -->
<div *ngFor="let hero of heroes; trackBy:trackByHeroes">({{hero.id}}) {{hero.fullName}}</div>
```

<br>
## * and <template>
- The * is a bit of syntactic sugar that makes it easier to read and write directives that modify HTML layout with the help of templates.
- NgFor, NgIf, NgSwitch 디렉티브의 밑바닥에는 template 태그(디렉티브?)가 존재한다.

### Expanding \*ngIf
```html
<hero-detail *ngIf="currentHero" [hero]="currentHero"></hero-detail>

<!-- 위 에제는 아래와 동일함 -->
<hero-detail template="ngIf:currentHero" [hero]="currentHero"></hero-detail>

<!-- 좀 더 풀어서 작성하면 -->
<template [ngIf]="currentHero">
  <hero-detail [hero]="currentHero"></hero-detail>
</template>
```

### Expanding \*ngSwitch
```html
<span [ngSwitch]="toeChoice">

  <!-- with *NgSwitch -->
  <span *ngSwitchCase="'Eenie'">Eenie</span>
  <span *ngSwitchCase="'Meanie'">Meanie</span>
  <span *ngSwitchCase="'Miney'">Miney</span>
  <span *ngSwitchCase="'Moe'">Moe</span>
  <span *ngSwitchDefault>other</span>

  <!-- with <template> -->
  <template [ngSwitchCase]="'Eenie'"><span>Eenie</span></template>
  <template [ngSwitchCase]="'Meanie'"><span>Meanie</span></template>
  <template [ngSwitchCase]="'Miney'"><span>Miney</span></template>
  <template [ngSwitchCase]="'Moe'"><span>Moe</span></template>
  <template ngSwitchDefault><span>other</span></template>

</span>
```

### Expanding \*ngFor
```html
<hero-detail *ngFor="let hero of heroes; trackBy:trackByHeroes" [hero]="hero"></hero-detail>

<hero-detail template="ngFor let hero of heroes; trackBy:trackByHeroes" [hero]="hero"></hero-detail>

<template ngFor let-hero [ngForOf]="heroes" [ngForTrackBy]="trackByHeroes">
  <hero-detail [hero]="hero"></hero-detail>
</template>
```

## Template reference variables
- _*template reference variable*_ 은 DOM 엘리먼트 혹은 디렉티브를 템플릿에서 직접 참조하기 위해 사용한다.

### Referencing a template reference variable
- _*template reference variable*_ 의 이름은 템플릿 내에서 유니크해야 한다.
```html
<!-- phone refers to the input element; pass its `value` to an event handler -->
<input #phone placeholder="phone number">
<button (click)="callPhone(phone.value)">Call</button>

<!-- 위 코드를 좀더 풀어서 작성하면 -->
<input ref-fax placeholder="fax number">
<button (click)="callFax(fax.value)">Fax</button>
```

### How a variable gets its value
- 그러하다.

### NgForm and template reference variables
- NgForm 디렉티브 인스턴스를 참조 하는 예제
```html
<form (ngSubmit)="onSubmit(theForm)" #theForm="ngForm">
  <div class="form-group">
    <label for="name">Name</label>
    <input class="form-control" name="name" required [(ngModel)]="currentHero.firstName">
  </div>
  <button type="submit" [disabled]="!theForm.form.valid">Submit</button>
</form>
```

## Input and output properties
** 모든 컴포넌트는 디렉티브이다!!
- 바인딩은 크게 Target 과 Source 로 나뉜다.
- 바인딩의 target은 '=' 왼쪽에 위치하고, source는 오른쪽에 위치한다.
- source로 사용되는 경우 디렉티브의 프로퍼티라면 추가적인 작업 없이 자유롭게 사용할 수 있다.
- 하지만 target으로 사용되는 경우 디렉티브의 프로퍼티에 @Input, @Output 디렉티브를 이용해서 명시해줘야 한다.
```html
<img [src]="iconUrl"/>
<button (click)="onSave()">Save</button>

<hero-detail [hero]="currentHero" (deleteRequest)="deleteHero($event)">
</hero-detail>
```


### Declaring input and output properties
```js
// @Input, @Output 데코레이터를 사용하는 예제
@Input()  hero: Hero;
@Output() deleteRequest = new EventEmitter<Hero>();

// 위 코드를 아래와 같이 @Component 데코레이터의 inputs, outputs 메타 데이터로도 정의할 수 있지만... 비추!!
@Component({
  inputs: ['hero'],
  outputs: ['deleteRequest'],
})
```

### Input or output?
- Input properties usually receive data values. Output properties expose event producers, such as EventEmitter objects.
![예제 이미지](https://angular.io/resources/images/devguide/template-syntax/input-output.png)

### Aliasing input/output properties
- 디렉티브의 프로퍼티 이름과 템플릿에서 사용하는 프로퍼티 이름을 다르게 사용할 수 있다.
  + 자세한 내용은 attribute directive 에서...
```html
<div (myClick)="clickMessage=$event">click with myClick</div>
```
```js
@Output('myClick') clicks = new EventEmitter<string>(); //  @Output(alias) propertyName = ...
```

## Template expression operators
- 앨귤라 템플릿 표현식 만의 특별한 연산자에 대한 내용

### The pipe operator ( | )
- angular1 에서 filter 연산자와 동일
```html
<div>Title through uppercase pipe: {{title | uppercase}}</div>

<!-- Pipe chaining: convert title to uppercase, then to lowercase -->
<div>
  Title through a pipe chain:
  {{title | uppercase | lowercase}}
</div>

<!-- pipe with configuration argument => "February 25, 1970" -->
<div>Birthdate: {{currentHero?.birthdate | date:'longDate'}}</div>

<!-- json 파이프를 이용한 디버깅 예제 -->
<div>{{currentHero | json}}</div>
```

### The safe navigation operator ( ?. ) and null property paths
- 자바에서 유명한 NullPointerException을 방지하기 위한 연산자 (grails 템플릿에서 처음 접함)
  + angular1 에서는 일괄적으로 null 체크를 해줬었는데...
```html
The current hero's name is {{currentHero?.firstName}}
```
