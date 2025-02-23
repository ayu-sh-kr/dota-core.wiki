# Introduction to `Dota Core`
`dota-core` is a utility library for creating and managing web components. It provides clean API and functions to manage aspects such as `Property Binding`, `Event Binding`, `Listeners`, `Reactivity` etc. The library aims to simplify the development of web components by offering tools to efficiently manage component properties, events, and their interactions.

It provides automation for repetitive tasks such as defining web components, binding properties on them and adding reactivity. Written entirely in TypeScript, it provides developers with a solid foundation to build scalable and maintainable web components efficiently.

# Installation
To install this package use the `npm` command below
```bash
npm install @ayu-sh-kr/dota-core
```

# Creating a Web Component
```typescript
import {BaseElement, Component} from '@ayu-sh-kr/dota-core';

@Component({
    selecter: 'hello-dota',
    shadow: false
})
class MyComponent extends BaseElement {

    name = 'Dota';
    
    constructor() {
        super();
    }
    
    render() {
        // language=HTML
        return `
        <div>Hello ${this.name}</div>
        `
    }

}

```


