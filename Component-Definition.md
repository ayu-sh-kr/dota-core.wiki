# The Component Definition
As discussed on the [Getting-Started](Getting-Started.md) the `@Component` decorator is used for storing metadata
related to the definition of the component itself. Using the `reflect-metada` library, `dota-core` stores
information such as html selector of the component, whether component will be rendered in shadow dom or normal
dom. Apart from this it stores a reference to the component itself for initialization purpose
with `bootstrap` method.

```typescript
import {Component} from '@ayu-sh-kr/dota-core'

@Component({
    selector: 'hello-dota',
    shadow: false
})
export class HelloComponent extends BaseElement {

    name = 'Dota';
    
    constructor() {
        super();
    }
    
    render(): string {
        return `Hello ${this.name}`
    }

}
```

### Selector

The `selector` property in the `@Component` decorator is used to define the custom HTML tag name for the web component. This tag name is used to instantiate the component in HTML.

#### Rules for Selector
- The selector must contain a hyphen (`-`).
- The selector should be in lowercase letters as per the Web Components specification.

#### Example

Here is an example of how to define a selector in the `@Component` decorator:

```typescript
import { Component } from '@ayu-sh-kr/dota-core';

@Component({
    selector: 'hello-dota',
    shadow: false
})
export class HelloComponent extends BaseElement {

    name = 'Dota';

    constructor() {
        super();
    }

    render(): string {
        return `Hello ${this.name}`;
    }

}
```

In this example, the selector `hello-dota` is used to define the custom HTML tag for the `HelloComponent`. This tag can then be used in HTML to instantiate the component:

```html
<hello-dota></hello-dota>
```

By following these rules and examples, you can define and use custom selectors for your web components effectively.

### Shadow

The `shadow` property in the `@Component` decorator is a boolean field that determines whether the component will use the Shadow DOM or not.

#### Usage

- If `shadow` is set to `true`, the component will be rendered inside a Shadow DOM.
- If `shadow` is set to `false`, the component will be rendered in the regular DOM.

#### Example

Here is an example of how to define the `shadow` property in the `@Component` decorator:

```typescript
import { Component } from '@ayu-sh-kr/dota-core';

@Component({
    selector: 'hello-dota',
    shadow: true
})
export class HelloComponent extends BaseElement {

    name = 'Dota';

    constructor() {
        super();
    }

    render(): string {
        return `Hello ${this.name}`;
    }

}
```

In this example, the `shadow` property is set to `true`, meaning the `HelloComponent` will be rendered inside a Shadow DOM.

#### How it Affects the DOM and Inner HTML

- **Shadow DOM**: When `shadow` is `true`, the component's DOM is encapsulated in a shadow root. This means that the styles and scripts inside the shadow root do not affect the main document and vice versa. This encapsulation helps in avoiding style conflicts and ensures that the component's internal structure is hidden from the main document.

- **Regular DOM**: When `shadow` is `false`, the component's DOM is part of the main document. This means that the styles and scripts inside the component can affect the main document and vice versa. This approach is less encapsulated but allows for easier interaction with the rest of the document.

#### Example of Shadow DOM

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shadow DOM Example</title>
</head>
<body>
  <hello-dota></hello-dota>
  <script type="module" src="./path-to-your-component.ts"></script>
</body>
</html>
```

### BaseElement class

