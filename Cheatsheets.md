[![homepage](https://img.shields.io/badge/bemkit-cheatsheet-green.svg?maxAge=3600)](https://mazipan.github.io/bem-kit/demo)

### Sample components BEM-Kit usage

## Grids

### 12 Column
We have 12 column grids, you can use like : 

```html
  <div class="grid__row">
    <div class="grid__col-12">grid__col-12</div>
  </div> 
  <div class="grid__row">
    <div class="grid__col-3">grid__col-3</div>
    <div class="grid__col-3">grid__col-3</div>
    <div class="grid__col-6">grid__col-6</div>
  </div>
```

### Grid offset
We also support `offset` to give margin in left

```html
  <div class="grid__row">
    <div class="grid__offset-1">grid__offset-1</div>
  </div>
  <div class="grid__row">
    <div class="grid__offset-2">grid__offset-2</div>
  </div>
  <div class="grid__row">
    <div class="grid__offset-3">grid__offset-3</div>
  </div>
```

### Flexbox
You can use flex to split your grid into same width

```html
<div class="grid__flex">
  <div class="grid__item">div in flex box</div>
  <div class="grid__item">div in flex box</div>
  <div class="grid__item">div in flex box</div>
</div>
```

## Buttons

## Labels

## Form

## Card

## Modal

## Table