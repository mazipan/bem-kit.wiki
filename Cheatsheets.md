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

See demo and preview of our `grids` [here](https://mazipan.github.io/bem-kit/demo/#grids)

## Buttons
We have buttons with colors : `green, red, blue, orange, gray, white`.

We also have many type of buttons that you can mix and match, here the list : 

### Basic Button
```html
<button class="button button--green">button button--green</button>
<button class="button button--red">button button--red</button>
<button class="button button--blue">button button--blue</button>
<button class="button button--orange">button button--orange</button>
<button class="button button--gray">button button--gray</button>
```

### Button Using Link
```html
<a href="javascript:void(0)" class="button button--green">button button--green</a>
<a href="javascript:void(0)" class="button button--red">button button--red</a>
<a href="javascript:void(0)" class="button button--blue">button button--blue</a>
<a href="javascript:void(0)" class="button button--orange">button button--orange</a>
<a href="javascript:void(0)" class="button button--gray">button button--gray</a>
```

### Button Outline
```html
<button class="button button-outline--green">button button-outline--green</button>
<button class="button button-outline--red">button button-outline--red</button>
<button class="button button-outline--blue">button button-outline--blue</button>
<button class="button button-outline--orange">button button-outline--orange</button>
<button class="button button-outline--gray">button button-outline--gray</button>
```

### Button with Border Radius
```html
<button class="button button--radius button--green">button button--radius button--green</button>
<button class="button button--radius button--red">button button--radius button--red</button>
<button class="button button--radius button--blue">button button--radius button--blue</button>
<button class="button button--radius button--orange">button button--radius button--orange</button>
<button class="button button--radius button--gray">button button--radius button--gray</button>
```

### Button Dropdown
```html
<button class="button button--dropdown button--gray">
  <i class="fa fa-cog"></i> 

  <ul class="button__menu" role="menu">
    <li><a href="#">25</a></li>
    <li><a href="#">50</a></li>
    <li><a href="#">100</a></li>
  </ul>
</button>
```

See demo and preview of our `buttons` [here](https://mazipan.github.io/bem-kit/demo/#buttons)

## Labels
Same with `buttons` we have with these colors for labels : `green, red, blue, orange, gray, white`.

Here example how to use our `labels` components : 

### Label Flat
```html
<span class="label label--green">label--green</span>
<span class="label label--green">99</span>
```

### Label Flat With Border Radius
```html
<span class="label label--green label--radius">label--green</span>
<span class="label label--green label--radius">99</span>
```

### Label Outline
```html
<span class="label label-outline--green">label--green</span>
<span class="label label-outline--green">99</span>
```

### Label Outline With Border Radius
```html
<span class="label label-outline--green label--radius">label--green</span>
<span class="label label-outline--green label--radius">99</span>
```

See demo and preview of our `labels` [here](https://mazipan.github.io/bem-kit/demo/#labels)

## Form

## Card

## Modal

## Table