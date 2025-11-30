# @nuka9510/el-util-action - Wiki

* @nuka9510/el-util plugin util action

---

## Install

```shell
npm i @nuka9510/el-util-action
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util-action": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action/dist/esm/index.min.mjs"
    }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util-action": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action@latest/dist/esm/index.min.mjs"
    }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util-action": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action@<specific-version>/dist/esm/index.min.mjs"
    }
  }
</script>
```

---

## Usage

* js

```js
elUtilAction.Action;
```

* mjs

```js
import { Action } from "@nuka9510/el-util-action";
```

* cjs

```js
const elUtilAction = require('@nuka9510/el-util-action');

elUtilAction.Action;
```

---

## [Interfaces](https://github.com/nuka9510/el-util-action/wiki/Interfaces)
* **[ChildCloseEventDetail](https://github.com/nuka9510/el-util-action/wiki/Interfaces#childcloseeventdetail)**

---

## [Types](https://github.com/nuka9510/el-util-action/wiki/Types)
* **[ChildCloseEvent](https://github.com/nuka9510/el-util-action/wiki/Types#childcloseevent)**
* **[ChildCloseEventOption](https://github.com/nuka9510/el-util-action/wiki/Types#childcloseeventoption)**

---

## [Classes](https://github.com/nuka9510/el-util-action/wiki/Classes)

* **[Action](https://github.com/nuka9510/el-util-action/wiki/Classes#action)**
  * [Static methods](https://github.com/nuka9510/el-util-action/wiki/Classes#static-methods)

---

## [Actions](https://github.com/nuka9510/el-util-action/wiki/Actions)

* **[sub-select](https://github.com/nuka9510/el-util-action/wiki/Actions#sub-select)**
* **[check-all](https://github.com/nuka9510/el-util-action/wiki/Actions#check-all)**
* **[win-open](https://github.com/nuka9510/el-util-action/wiki/Actions#win-open)**
* **[win-close](https://github.com/nuka9510/el-util-action/wiki/Actions#win-close)**
* **[number-only](https://github.com/nuka9510/el-util-action/wiki/Actions#number-only)**
* **[clipboard](https://github.com/nuka9510/el-util-action/wiki/Actions#clipboard)**
* **[check](https://github.com/nuka9510/el-util-action/wiki/Actions#check)**
* **[child-close](https://github.com/nuka9510/el-util-action/wiki/Actions#child-close)**

---

## Example

```
┌── js
│  └── index.mjs
└── view
   └── index.html
```

* `js/index.mjs`

```js
import { Common, Plugin } from "@nuka9510/el-util";
import { Action } from "@nuka9510/el-util-action";

class Index extends Common {
  constructor() {
    super();

    Plugin.append(Action.plugin(this));

    this.init();
  }

}

new Index();
```

* `view/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <div style="display: flex;">
    <input type="checkbox" data-eu-action="check-all" data-eu-target="test">
    <input type="checkbox" data-eu-name="test">
    <input type="checkbox" data-eu-name="test">
  </div>
</body>
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util/dist/esm/index.min.mjs",
      "@nuka9510/el-util-action": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util-action/dist/esm/index.min.mjs"
    }
  }
</script>
<script src="../js/index.mjs" type="module"></script>
</html>
```