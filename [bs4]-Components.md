<details>
  <summary>Alert</summary>

```blade
@component('bootstrap-components::alert', ['severity' => 'danger'])
    This is the alert message
@endcomponent
```
Arguments:
- severity => success / info / warning / danger (required)
- class
- dismissible => true / false
- animate => true / false
</details>


### Button group


### Cards


### Carousel


### Collapse


### Dropdowns


### Forms


### Input group


### Jumbotron

```blade
@component('bootstrap-components::jumbotron')
        @slot('heading')
            Jumbotron
        @endslot

        Hello world!
@endcomponent
```
Arguments:
- class
- fullwidth => true / false

Slots:
- heading

### List group


### Navs


### Navbar


### Pagination


### Progressbar

```blade
@component('bootstrap-components::progress', ['value' => 75]) 
    // Extra bars
@endcomponent
```
Arguments:
- class
- value
- min (default: 0)
- max (default: 100)

Slots:
- extra bars (default slot)

### Modal

```blade
@component('bootstrap-components::modal')
    @slot('title')
        This is the title
    @endslot

    This is the content of the modal

    @slot('title')
        This is the footer
    @endslot
@endcomponent
```
Arguments:
- animation (default: fade)
- class
- id

Slots:
- title
- footer