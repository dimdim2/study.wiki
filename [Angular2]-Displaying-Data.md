# Displaying Data
- 프로퍼티 바인딩
  + Angular Component의 프로퍼티들을 템플릿에 바인딩하여 보여준다.

## Showing component properties with interpolation
- interpolation 문법을 이용해 컴포넌트의 프로퍼티를 템플릿에 바인딩할 수 있다. (angular1 이랑 동일한 문법)
- 프로퍼티 바인딩을 사용하면, 데이터 변경이 있을때 앵귤라가 알아서 뷰에 반영해준다.
```js
import { Component } from '@angular/core';
@Component({
  selector: 'my-app',
  template: `
    <h1>{{title}}</h1>
    <h2>My favorite hero is: {{myHero}}</h2>
    `
})
export class AppComponent {
  title = 'Tour of Heroes';
  myHero = 'Windstorm';
}
```

## Template inline or template file?
- 컴포넌트의 템플릿은 inline template과 templateUrl 메타데이터를 이용하여 별도의 파일로 분리할 수 있다.

## Constructor or variable initialization?
```js
export class AppCtorComponent {
  title: string;
  myHero: string;

  constructor() {
    this.title = 'Tour of Heroes';
    this.myHero = 'Windstorm';
  }
}
```

## Showing an array property with \*ngFor
```js
export class AppComponent {
  title = 'Tour of Heroes';
  heroes = ['Windstorm', 'Bombasto', 'Magneta', 'Tornado'];
  myHero = this.heroes[0];
}
```
```html
  <h1>{{title}}</h1>
  <h2>My favorite hero is: {{myHero}}</h2>
  <p>Heroes:</p>
  <ul>
    <li *ngFor="let hero of heroes">
      {{ hero }}
    </li>
  </ul>
```

## Creating a class for the data
```js
export class Hero {
  constructor(
    public id: number,  // typescript syntax sugar
    public name: string) { }
}
```

## Using the Hero class
```js
heroes = [
  new Hero(1, 'Windstorm'),
  new Hero(13, 'Bombasto'),
  new Hero(15, 'Magneta'),
  new Hero(20, 'Tornado')
];
myHero = this.heroes[0];
```

```html
template: `
  <h1>{{title}}</h1>
  <h2>My favorite hero is: {{myHero.name}}</h2>
  <p>Heroes:</p>
  <ul>
    <li *ngFor="let hero of heroes">
      {{ hero.name }}
    </li>
  </ul>
`
```

## Conditional display with NgIf
- \*ngIf 디렉티브는 Dom을 추가/제거 하는 방식으로 동작함. ngIf에 의해 추가/삭제 되는 Dom이 거대한 경우, [hidden] 프로퍼티 바인딩을 사용하는 것이 성능개선에 도움이 될 수 있다.
  + [hidden] 프로퍼티 바인딩을 사용하는 경우 CSS 정의에 따라 정상동작하지 않을 수 있으며, 좀 가독성이 떨어 지는 측면이 있다. (angular1의 ng-show에 해당하는게 있었으면...)
- \*ngIf 디렉티브 사용 예제
```js
<p *ngIf="heroes.length > 3">There are many heroes!</p>
```

## Summary
- Interpolation with double curly braces to display a component property.
- ngFor to display an array of items.
- A TypeScript class to shape the model data for your component and display properties of that model.
- ngIf to conditionally display a chunk of HTML based on a boolean expression.
