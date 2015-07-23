Swirl is an experiment designed to bringing styling into JS in order to add features such as:

 - Variables/control flow
 - Extensibility
 - Dependency management
 - Modularity
 - Dynamic computation (and updating)

## Stylesheet-Based Styling (Proposal)

```javascript
var sheet = new StyleSheet();
var rule = new sheet.Rule();

rule.color('#fff')
    .background('#000')
    .apply('.my-class');
```

## Simple Styling

```javascript
var style = new Style();

style.color('#000')
     .border('#000')
     .apply('div#my-element');
```

## Creating Classes

```javascript
class MyClass extends Style {
  constructor (bg) {
    this.color('#fff').background(bg);
  }
}
```

## Media Queries

```javascript
class MyClass extends Style {
  constructor () {
    this.on('max-width: 500px').width('100%')
        .on('min-width: 500px').width('200%');
  }
}
```

## Modules

```javascript
export class MyClass extends Style {
  constructor (color) {
    this.on('hover')
        .on('min-width: 300px')
        .boxShadow('inset 0 0 10px ' + color)
        .on('min-width: 500px')
        .boxShadow('none');
  }
}
```

## Using Classes

```javascript
var MyClass = require('my-class'),
    MyStyle = new MyClass('#000');

MyStyle.apply('.my-class, div > .other-class');
```

## Fallbacks

```javascript
MyStyle.background('first try', 'fallback-color');
```

## Vendor Prefixes

```javascript
// first arg is used for all the vendors
// that you do not specify for as well as
// the actual 'border-radius' rule
MyStyle.borderRadius('5px', {
  'webkit': '15px'
});
```

*The vendor and its prefix are checked at runtime and all rules not meant for that vendor are ignored rather than injected anyways. For example: `style.borderRadius('5px', { 'moz' : '15px' })` in chrome will generate `-webkit-border-radius: 5px;` and in firefox: `-moz-border-radius: 15px;`.*