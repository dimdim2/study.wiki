# Hierarchical Injectors
- Angular's hierarchical dependency injection system supports nested injectors in parallel with the component tree.

## The Injector Tree
- An Angular application is a tree of components. Each component instance has its own injector! The tree of components parallels the tree of injectors.

> 앵귤라는 실제로는 각각의 컴포넌트마다 인젝터 인스턴스를 생성하지는 않는다. 모든 컴포넌트가 인젝터를 필요로 하는 것도 아니고, 성능상으로도 나쁘다.
> 그러나 모든 컴포넌트는 인젝터를 가지고 있고(다른 컴포넌트와 공유할 수 있음), 다수의 인젝터 인스턴스는 컴포넌트 트리 계층과는 다르게 구성된다. (논리적으로는 컴포넌트 구성과 동일하다고 생각해도 될 듯)

![컴포넌트 구성](https://angular.io/resources/images/devguide/dependency-injection/component-hierarchy.png)

- 말단 컴포넌트가 의존성을 요청하는 경우 컴포넌트가 소유한 인젝터로 부터 찾고, 존재하지 않으면, 부모 컴포넌트의 인젝터로 부타 찾는다. 이를 root 컴포넌트까지 따라간다. (못찾으면 에러 발생, 단 @Optional 데코레이터로 에러를 막을 수 있음)

- 계층 구조를 갖는 컴포넌트 구성에서 동일한 서비스에 대해 복수의 provider를 등록한 경우 ...
![인젝터 구성](https://angular.io/resources/images/devguide/dependency-injection/injector-tree.png)

## Component Injectors
```js
import { Component } from '@angular/core';
import { EditItem } from './edit-item';
import { HeroesService } from './heroes.service';
import { Hero } from './hero';
@Component({
  selector: 'heroes-list',
  template: `
    <div>
      <ul>
        <li *ngFor="let editItem of heroes">
          <hero-card
            [hidden]="editItem.editing"
            [hero]="editItem.item">
          </hero-card>
          <button
            [hidden]="editItem.editing"
            (click)="editItem.editing = true">
              edit
          </button>
          <hero-editor
            (saved)="onSaved(editItem, $event)"
            (canceled)="onCanceled(editItem)"
            [hidden]="!editItem.editing"
            [hero]="editItem.item">
          </hero-editor>
        </li>
      </ul>
    </div>`
})
export class HeroesListComponent {
  heroes: Array<EditItem<Hero>>;

  constructor(heroesService: HeroesService) {
    this.heroes = heroesService.getHeroes()
                               .map(item => new EditItem(item));
  }

  onSaved (editItem: EditItem<Hero>, updatedHero: Hero) {
    editItem.item = updatedHero;
    editItem.editing = false;
  }

  onCanceled (editItem: EditItem<Hero>) {
    editItem.editing = false;
  }
}
```
```js
export class Hero {
  name: string;
  power: string;
}
export class EditItem<T> {
  editing: boolean;
  constructor (public item: T) {}
}
```
```js
import { Component, Input } from '@angular/core';
import { Hero } from './hero';
@Component({
  selector: 'hero-card',
  template: `
    <div>
      <span>Name:</span>
      <span>{{hero.name}}</span>
    </div>`
})
export class HeroCardComponent {
  @Input() hero: Hero;
}
```
```js
import { Component, EventEmitter, Input, Output } from '@angular/core';
import { RestoreService } from './restore.service';
import { Hero } from './hero';
@Component({
  selector: 'hero-editor',
  providers: [RestoreService],
  template: `
    <div>
      <span>Name:</span>
      <input [(ngModel)]="hero.name"/>
      <div>
        <button (click)="onSaved()">save</button>
        <button (click)="onCanceled()">cancel</button>
      </div>
    </div>`
})
export class HeroEditorComponent {
  @Output() canceled = new EventEmitter();
  @Output() saved = new EventEmitter();

  constructor(private restoreService: RestoreService<Hero>) {}

  @Input()
  set hero (hero: Hero) {
    this.restoreService.setItem(hero);
  }

  get hero () {
    return this.restoreService.getItem();
  }

  onSaved () {
    this.saved.next(this.restoreService.getItem());
  }

  onCanceled () {
    this.hero = this.restoreService.restoreItem();
    this.canceled.next(this.hero);
  }
}
```
```js
export class RestoreService<T> {
  originalItem: T;
  currentItem: T;
  setItem (item: T) {
    this.originalItem = item;
    this.currentItem = this.clone(item);
  }
  getItem (): T {
    return this.currentItem;
  }
  restoreItem (): T {
    this.currentItem = this.originalItem;
    return this.getItem();
  }
  clone (item: T): T {
    // super poor clone implementation
    return JSON.parse(JSON.stringify(item));
  }
}
```
- RestoreService를 위한 프로바이더를 HeroEditorComponent에 등록!
  + AppModule 혹은 RootComponent에 RestoreService의 프로바이더를 등록하게 되면, 모든 컴포넌트에서 singleton 인스턴스를 공유하게 되면서 의도된대로 동작하지 않을 가능성이 높다.
  + 해서 HeroEditorComponent에 등록해야 한다.
  + By configuring a provider for the RestoreService on the HeroEditComponent, we get exactly one new instance of the RestoreServiceper HeroEditComponent.
  + provider를 root module에 등록해서 singleton 인스턴스를 공유할 것인가? 아니면 컴포넌트 별로 등록하여 컴포넌트에 dedicated된 인스턴스를 사용할 것인가? 그것은 케바케!!
