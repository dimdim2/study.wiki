# Attribute Directives
- Attribute Directive는 DOM element에 기능을 추가허거나 모양을 변경한다.

## Directives overview
1. Components—directives with a template.
2. Structural directives—change the DOM layout by adding and removing DOM elements.
3. Attribute directives—change the appearance or behavior of an element.

## Build a simple attribute directive
- Attribute Directive는 @Directive 데코레이터가 추가된 controller 클래스를 필요로 한다.


### Write the directive code
```js
import { Directive, ElementRef, Input, Renderer } from '@angular/core';

@Directive({ selector: '[myHighlight]' })  // selector의 값이 attribute 용 css selecto 임!!
export class HighlightDirective {
    constructor(el: ElementRef, renderer: Renderer) {
       renderer.setElementStyle(el.nativeElement, 'backgroundColor', 'yellow');
    }
}
```
- ElementRef는 DOM 엘리먼트 객체에 접근하기 위한 용도로 사용된다.
- Renderer는 DOM 엘리먼트의 스타일을 변경하기 위한 용도로 사용된다.
- 앵귤라는 디렉티브에 매칭되는 엘리먼트를 발견하며, 매번 새로운 디렉티브 controller 클래스 인스턴스를 새로 생성한다.

<br>
## Apply the attribute directive
- 위에서 정의한 디렉티브를 사용하는 예제
```html
<h1>My First Attribute Directive</h1>
<p myHighlight>Highlight me!</p>
```

- AppModule의 declarations 메타데이터에 디렉티브를 추가하는 예제
```js
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import { HighlightDirective } from './highlight.directive';
@NgModule({
  imports: [ BrowserModule ],
  declarations: [
    AppComponent,
    HighlightDirective // directive 추가
  ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```

<br>
## Respond to user-initiated events
- DOM 엘리먼트 객체에 직접 이벤트 리스너를 등록하면 아래와 같은 문제가 있다.
  + 직접 리스너를 정확히 작성해야 한다. (당연한거자나...)
  + 디렉티브가 제거될때 리스너를 잘 제거해야 한다. (메모리릭 방지)
  + DOM api를 직접 이용하는건 나이스한 방법이 아니다?? (그건 니 생각이고...)
```js
import { Directive, ElementRef, HostListener, Input, Renderer } from '@angular/core';

@Directive({
  selector: '[myHighlight]'
})
export class HighlightDirective {
  constructor(private el: ElementRef, private renderer: Renderer) { }

  @HostListener('mouseenter') onMouseEnter() {
    this.highlight('yellow');
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.highlight(null);
  }

  private highlight(color: string) {
    this.renderer.setElementStyle(this.el.nativeElement, 'backgroundColor', color);
  }
}
```
![디렉티브 예제짤](https://angular.io/resources/images/devguide/attribute-directives/highlight-directive-anim.gif)

<br>
## Pass values into the directive using data binding
- 디렉티브에 데이터를 전달해 보자!
```js
export class HighlightDirective {
  private _defaultColor = 'red';

  constructor(private el: ElementRef, private renderer: Renderer) { }

  @Input('myHighlight') highlightColor: string; // @Input 데코레이터를 이용하여 프로퍼티 바인딩 대상임을 명시한다.

  @HostListener('mouseenter') onMouseEnter() {
    this.highlight(this.highlightColor || this._defaultColor);
  }
  @HostListener('mouseleave') onMouseLeave() {
    this.highlight(null);
  }

  private highlight(color: string) {
    this.renderer.setElementStyle(this.el.nativeElement, 'backgroundColor', color);
  }
}
```

```html
<p [myHighlight]="color">Highlight me!</p>
```
- 아래와 같이 프로퍼티에 대한 별칭을 설정할 수 있다.
```js
@Input('myHighlight') highlightColor: string; // 템플릿에서 프로퍼티 바인딩할때 myHighlight 를 사용해야 한다.
```

- 전달받은 프로퍼티를 이용하여 색깔을 변경하는 예제
```js
@HostListener('mouseenter') onMouseEnter() {
  this.highlight(this.highlightColor || this._defaultColor);
}
```
- 위 변경사항을 사용하는 예제
```html
<h1>My First Attribute Directive</h1>
<h4>Pick a highlight color</h4>
<div>
  <input type="radio" name="colors" (click)="color='lightgreen'">Green
  <input type="radio" name="colors" (click)="color='yellow'">Yellow
  <input type="radio" name="colors" (click)="color='cyan'">Cyan
</div>
<p [myHighlight]="color">Highlight me!</p>
```

## Bind to a second property
- 추가적인 @Input 속성을 추가하여 복수의 프로퍼티 바인딩을 사용하는 예제
```js
@Input() set defaultColor(colorName: string){
  this._defaultColor = colorName || this._defaultColor;
}
```
- 위 변경사항을 사용하는 예제
```html
<p [myHighlight]="color" [defaultColor]="'violet'">
  Highlight me too!
</p>
```

## Summary
- Build a simple attribute directive to attach behavior to an HTML element.
- Use that directive in a template.
- Respond to events to change behavior based on an event.
- Use binding to pass values to the attribute directive.


### Appendix: Input properties
- 프로퍼티 바인딩의 대상이 대기 위해서는 @Input 데코레이터를 이용하여 명시해줘야 한다는 내용인 듯...
  + Template Syntax에서도 나왔던 이야기...
