[![homepage](https://img.shields.io/badge/bemkit-cheatsheet-green.svg?maxAge=3600)](https://mazipan.github.io/bem-kit/demo)

## Table of Contents

  1. [Colors](#colors)
  1. [Grids](#grids)
      - [12 Column](#12-column)
      - [Offset](#grid-offset)
      - [Flexbox](#flexbox)
  1. [Buttons](#buttons)
      - [Basic Button](#basic-button)
      - [Button Using Link](#button-using-link)
      - [Button With Border Radius](#button-with-border-radius)
      - [Button Dropdown](#button-dropdown)
  1. [Labels](#labels)
      - [Label Flat](#label-flat)
      - [Label Flat With Border Radius](#label-flat-with-border-radius)
      - [Label Outline Dropdown](#label-outline)
      - [Label Outline With Border Radius](#label-outline-with-border-radius)
  1. [Form](#form)
      - [Textfield, TextArea And Helper Text](#textfield-textarea-and-helper-text)
      - [Select](#select)
      - [Checkboxes](#checkboxes)
      - [Radio](#radio)
      - [Form Group](#form-group)
  1. [Alert](#alert)
  1. [Popover](#popover)
  1. [Tabs](#tabs)
      - [Tabs Vertical](#tabs-vertical)
      - [Tabs Horizontal](#tabs-horizontal)
  1. [Card](#card)
  1. [Modal](#modal)
  1. [Table](#table)
  1. [Pagination](#pagination)

## Colors
Some of components will have colors varians like buttons, labels, card, alert, etc.
All of that colors should have same varians because using same variable to generate.
The colors is : `green, red, blue, orange, gray, white`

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

### Textfield, TextArea And Helper Text
```html
<input class="textfield" id="textfield-1" placeholder="textfield" />
<input class="textfield textfield--shadow" id="textfield-2" placeholder="textfield textfield--shadow"/>
<input class="textfield textfield--error" id="textfield-3" placeholder="textfield textfield--error"/>
<input class="textfield textfield--radius" id="textfield-4" placeholder="textfield textfield--radius"/>
<input class="textfield textfield--large" id="textfield-5" placeholder="textfield textfield--large" />

<textarea class="textfield" id="textarea-1" rows="3" placeholder="textfield"></textarea>
<textarea class="textfield textfield--large" id="textarea-2" rows="3" placeholder="textfield"></textarea>

<span class="textfield__helper">This is helper text<span>
<span class="textfield__error">This is helper error message<span>
```

### Select
```html
<select class="select" id="select_box-1">
  <option value="1">1</option>
  <option value="2">2</option>
  <option value="3">3</option>
</select>
```

### Checkboxes
```html
<input class="checkbox" type="checkbox" id="checkbox-1" name"checkbox"/>
<label for="checkbox-1">Check 1</label>
<input class="checkbox" type="checkbox" id="checkbox-2" name"checkbox"/>
<label for="checkbox-2">Check 2</label>
<input class="checkbox" type="checkbox" id="checkbox-3" name"checkbox"/>
<label for="checkbox-3">Check 3</label>
```

### Radio
```html
<input class="radio" type="radio" id="radio-1" name"radio"/>
<label for="radio-1">Yes</label>
<input class="radio" type="radio" id="radio-2" name"radio"/>
<label for="radio-2">No</label>
<input class="radio" type="radio" id="radio-3" name"radio--blue"/>
<label for="radio-3">Yes</label>
<input class="radio" type="radio" id="radio-4" name"radio--blue"/>
<label for="radio-4">No</label>
```

### Form Group

#### Label And Textfield
```html
<div class="form__group">
    <div class="form__label">
        I am label :
    </div>
    <input class="textfield" placeholder="I am placeholder">
</div>
```

#### Label And Textfield (Required)
```html
<div class="form__group">
    <div class="form__label form__label--required">
        I am required label :
    </div>
    <input class="textfield" placeholder="I am placeholder">
</div>
```

#### Label And Checkbox/Radio
```html
<div class="form__group">
    <div class="form__label">
        I am label :
    </div>
    <div class="form__wrapper">
        <input class="checkbox" type="checkbox" id="checkbox-form-1" name "checkbox-form"="">
        <label for="checkbox-form-1">Check 1</label>
        <input class="checkbox" type="checkbox" id="checkbox-form-2" name "checkbox-form"="">
        <label for="checkbox-form-2">Check 2</label>
    </div>
</div>
<div class="form__group">
    <div class="form__label">
        I am label :
    </div>
    <div class="form__wrapper">
        <input class="radio" type="radio" id="radio-form-1" name="radio-form">
        <label for="radio-form-1">Yes</label>
        <input class="radio" type="radio" id="radio-form-2" name="radio-form">
        <label for="radio-form-2">No</label>
    </div>
</div>
```

#### Textfield With Icon
```html
<div class="form__group">
    <div class="form__icon form__icon--radius-left">
        Rp.
    </div>
    <input class="textfield" placeholder="I am placeholder">
</div>
<div class="form__group">
    <input class="textfield" placeholder="I am placeholder">
    <div class="form__icon form__icon--radius-right">
        @gmail.com
    </div>
</div>
```

See demo and preview of our `forms` [here](https://mazipan.github.io/bem-kit/demo/#forms)


## Alert
```html
<div class="alert alert--radius alert--green">
  <a href="javascript:void(0)" class="alert__close">x</a>
  <strong>Info!</strong> alert alert--radius alert--green
</div> 
<div class="alert alert--radius alert--red">
  <a href="javascript:void(0)" class="alert__close">x</a>
  <strong>Info!</strong> alert alert--radius alert--red
</div> 
<div class="alert alert--radius alert--blue">
  <a href="javascript:void(0)" class="alert__close">x</a>
  <strong>Info!</strong> alert alert--radius alert--blue
</div> 
<div class="alert alert--radius alert--orange">
  <a href="javascript:void(0)" class="alert__close">x</a>
  <strong>Info!</strong> alert alert--radius alert--orange
</div> 
<div class="alert alert--radius alert--gray">
  <a href="javascript:void(0)" class="alert__close">x</a>
  <strong>Info!</strong> alert alert--radius alert--gray
</div>
```

## Popover
```html
<div class="popover">
  <span>Hover Me, I am popover !</span>
  <div class="popover__content">
    Hello, I am popover__content !
  </div>
</div>
```

## Tabs

### Tabs Vertical
```html
<ul class="tabs tabs--vertical">
  <li class="tabs__itemv tabs__itemv--active" data-target="#overview">
    <a href="#overview">Overview</a>
  </li>
  <li class="tabs__itemv" data-target="#typography">
    <a href="#typography">Typography</a>
  </li>
  <li class="tabs__itemv" data-target="#grids">
    <a href="#grids">Grids</a>
  </li>
  <li class="tabs__itemv" data-target="#buttons">
    <a href="#buttons">Buttons</a>
  </li>
  <li class="tabs__itemv" data-target="#forms">
    <a href="#forms">Forms</a>
  </li>
  <li class="tabs__itemv" data-target="#table">
    <a href="#table">Table</a>
  </li>
</ul>
```

### Tabs Horizontal
```html
<ul class="tabs">
  <li class="tabs__item tabs__item--active" data-target="#overview">
    <a href="#overview">Overview</a>
  </li>
  <li class="tabs__item" data-target="#typography">
    <a href="#typography">Typography</a>
  </li>
  <li class="tabs__item" data-target="#grids">
    <a href="#grids">Grids</a>
  </li>
  <li class="tabs__item" data-target="#buttons">
    <a href="#buttons">Buttons</a>
  </li>
  <li class="tabs__item" data-target="#forms">
    <a href="#forms">Forms</a>
  </li>
  <li class="tabs__item" data-target="#table">
    <a href="#table">Table</a>
  </li>
</ul>
```

## Card
We have card with colors `green, red, blue, orange, gray, white`.

### Card Flat
```html
<div class="card card--green">
   <div class="card__header">
      <div class="card__title">Title Card</div>
       <div class="card__tools">
            <i class="fa fa-cog"></i>
       </div>
   </div>

   <div class="card__content">
        Sample of content
   </div>
</div>
```


### Card With Border Radius
```html
<div class="card card--green card--radius">
   <div class="card__header">
      <div class="card__title">Title Card</div>
       <div class="card__tools">
            <i class="fa fa-cog"></i>
       </div>
   </div>

   <div class="card__content">
        Sample of content
   </div>
</div>
```

See demo and preview of our `card` [here](https://mazipan.github.io/bem-kit/demo/#card)

## Modal
For create modal you should add some `attribute` in element that will triggered open modal, the attributes is `data-show="modal"` and `data-target="modal_id"`. Then in modal snippet you should add attribute `role="modal"`. Here the example : 

### Plain Modal
```html
<button class="button button--blue" data-show="modal" data-target="modalPlain">
  Open Modal 
</button>

<div id="modalPlain" class="modal" role="modal">
  <div class="modal__content">
    <div class="modal__header">
      <span class="modal__close">×</span>
      <h2>Modal Header</h2>
    </div>
    <div class="modal__body">
      <p>Some text in the Modal Body</p>
    </div>
    <div class="modal__footer">
      <h3>Modal Footer</h3>
    </div>
  </div>
</div>
```

### Modal with Blue Theme
```html
<button class="button button--blue" data-show="modal" data-target="modalBlue">
  Open Modal 
</button>

<div id="modalBlue" class="modal" role="modal">
  <div class="modal__content">
    <div class="modal__header modal__header--blue">
      <span class="modal__close">×</span>
      <h2>Modal Header</h2>
    </div>
    <div class="modal__body">
      <p>Some text in the Modal Body</p>
    </div>
    <div class="modal__footer modal__footer--blue">
      <h3>Modal Footer</h3>
    </div>
  </div>
</div>
```

### Modal with Border
```html
<button class="button button--blue" data-show="modal" data-target="modalBorder">
  Open Modal 
</button>

<div id="modalBorder" class="modal" role="modal">
  <div class="modal__content">
    <div class="modal__header modal__header--border">
      <span class="modal__close">×</span>
      <h2>Modal Header</h2>
    </div>
    <div class="modal__body">
      <p>Some text in the Modal Body</p>
    </div>
    <div class="modal__footer modal__footer--border">
      <h3>Modal Footer</h3>
    </div>
  </div>
</div>
```

See demo and preview of our `modal` [here](https://mazipan.github.io/bem-kit/demo/#modal)

## Table
We have default table with basic layout, you can follow the example below : 
```html
<table class="table">
  <thead class="table__head">
    <tr>
      <th class="table__sort--asc" sortable="true">#</th>
      <th class="table__sort--desc" sortable="true">First Name</th>
      <th>Last Name</th>
      <th>Username</th>
    </tr>
  </thead>
  <tbody class="table__body">
    <tr>
      <td>1</td>
      <td>Mark</td>
      <td>Otto</td>
      <td>@mdo</td> </tr>
    <tr>
      <td>2</td>
      <td>Jacob</td>
      <td>Thornton</td>
      <td>@fat</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Larry</td>
      <td>the Bird</td>
      <td>@twitter</td>
    </tr>
  </tbody>
</table>
```

See demo and preview of our `table` [here](https://mazipan.github.io/bem-kit/demo/#table)

## Pagination
We have two varian of pagination : 

### Basic Pagination
```html
<ul class="pager"> 
  <li> 
    <a href="javascript:void(0)" class="pager__page">Previous</a> 
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">1</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">2</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">3</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">4</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">5</a>
  </li> 
  <li> 
    <a href="javascript:void(0)" class="pager__page">Next</a> 
  </li> 
</ul>
```

### Pagination with Border Radius
```html
<ul class="pager pager--radius"> 
  <li> 
    <a href="javascript:void(0)" class="pager__page">Previous</a> 
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">1</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">2</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">3</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">4</a>
  </li> 
  <li>
    <a href="javascript:void(0)" class="pager__page">5</a>
  </li> 
  <li> 
    <a href="javascript:void(0)" class="pager__page">Next</a> 
  </li> 
</ul>
```

See demo and preview of our `pagination` [here](https://mazipan.github.io/bem-kit/demo/#table)