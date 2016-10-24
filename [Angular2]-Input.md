# User Input
- 사용자의 입력은 Dom 이벤트를 발생시킨다.
- 그리고 Anguar는 이벤트 바인딩을 통해 Dom 이벤트를 처리할 수 있다.

## Binding to user input events
- 이벤트 바인딩 예제
```html
<button (click)="onClickMe()">Click me!</button>
```
- 이벤트 바인딩에서 따움표 사이에 있는 텍스트는 template statement다.
- template statement는 몇가지 제약과 약간의 트릭이 가미된 javascript statement다.
- template statement의 execution context(실행 문맥?)는 템플릿을 콘트롤하는 컴포넌트 객체다.

## Get user input from the $event object
- 템플릿의 이벤트 바인딩에서 사용되는 $event 변수는 표준 DOM 이벤트 객체다.
  ㄴ 따라서 $event.target 프로퍼티를 이용하여 DOM 엘리먼트 객체에 접근할 수 있다.
```html
template: `
  <input (keyup)="onKey($event)">
  <p>{{values}}</p>
`
```

```js
export class KeyUpComponent_v1 {
  values = '';
  // without strong typing
  onKey(event:any) {  // typescript의 any 타입은...
    this.values += event.target.value + ' | ';
  }
}
```

- event 파라미터의 타입을 any 대신 KeyboardEvent 타입으로 사용하는 예제
```js
export class KeyUpComponent_v1 {
  values = '';
  // with strong typing
  onKey(event: KeyboardEvent) {
    this.values += (<HTMLInputElement>event.target).value + ' | ';
  }
}
```
> typscript는 일반적으로 좀 강력크한 타입체크가 가능하도록 코딩하는 것을 권장한다. <br>
> But, DOM event 객체를 강력크한 타입체크가 되도록 하는 경우, 컴포넌트가 템플릿과 타이트하게 묶이는 결과를 낳고, 이는 관심사분리(speration of concerns)관점에서 그닥이다. <br>
> 해서 다음 예제를 통해서 해당 이슈를 깔끔하게 처리하는 방법을 다음 내용에서 소개할 것이다. <br>

## Get user input from a template reference variable
- Angular has a syntax feature called **template reference variables**.
  + DOM Element 객체에 접근할 수 있는 문법
```js
// 템플릿에 이벤트 바인딩을 하지 않으며, 원하는데로 동작하지 않는다.
// 해서 아무런 처리도 하지 않는 (keyup) 이벤트 바인딩을 추가한 것임
@Component({
  selector: 'loop-back',
  template: `
    <input #box (keyup)="0">
    <p>{{box.value}}</p>
  `
})
export class LoopbackComponent { }
```

```js
// template reference variable을 이용해 조금 더 개선한? 예제
@Component({
  selector: 'key-up2',
  template: `
    <input #box (keyup)="onKey(box.value)">
    <p>{{values}}</p>
  `
})
export class KeyUpComponent_v2 {
  values = '';
  onKey(value: string) {
    this.values += value + ' | ';
  }
}
```

## Key event filtering (with key.enter)
- (keyup.enter) 이벤트 바인딩을 이용하여 엔터키가 입력된 경우에만 반응하는 예제
```js
@Component({
  selector: 'key-up3',
  template: `
    <input #box (keyup.enter)="values=box.value">
    <p>{{values}}</p>
  `
})
export class KeyUpComponent_v3 {
  values = '';
}
```

## On blur
- blur 이벤트 바인딩 예제
  + (keyup.enter) 만 사용하면, 엔터를 입력하지 않고, focus out 하면... (지라이슈등록??)
```js
@Component({
  selector: 'key-up4',
  template: `
    <input #box
      (keyup.enter)="values=box.value"
      (blur)="values=box.value">

    <p>{{values}}</p>
  `
})
export class KeyUpComponent_v4 {
  values = '';
}
```

## Put it all together
- 이번 가이드 문서의 끝판왕 예제 코드
```js
@Component({
  selector: 'little-tour',
  template: `
    <input #newHero
      (keyup.enter)="addHero(newHero.value)"
      (blur)="addHero(newHero.value); newHero.value='' ">

    <button (click)=addHero(newHero.value)>Add</button>

    <ul><li *ngFor="let hero of heroes">{{hero}}</li></ul>
  `
})
export class LittleTourComponent {
  heroes = ['Windstorm', 'Bombasto', 'Magneta', 'Tornado'];
  addHero(newHero: string) {
    if (newHero) {
      this.heroes.push(newHero);
    }
  }
}
```
### Use template variables to refer to elements
- template reference variable은 형제 & 자식 엘리먼트에서도 사용 가능하다!
### Pass values, not elements
- DOM event 와 element 객체 대신 value(string type)값을 전달하여 위에서 말한 이슈를 해결하였다! (템플릿과 컴포넌트 관계가 소원해졌다.)
### Keep template statements simple
- 위 끝판왕 예제에서 (blur) 이벤트 바인딩에서 컴포넌트가 DOM 객체에 접근할 수 없는 관계로, statement 가 좀 복작복작하다는 단점이 있다.
- 해서, Forms 가이드 문서에서 좀 더 깔끔한 방안을 제시할 것이다.
> 템플릿 데이터/이벤트 바인딩에 복잡한 template statement 를 사용하지 말아라! 그런건 컴포넌트에 집어 넣어라

## Summary
- We've mastered the basic primitives for responding to user input and gestures. As powerful as these primitives are, they are a bit clumsy for handling large amounts of user input. We're operating down at the low level of events when we should be writing two-way bindings between data entry fields and model properties.
