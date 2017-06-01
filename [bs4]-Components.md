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

<details>
    <summary>Button group</summary>
</details>

<details>
    <summary>Cards</summary>
</details>

<details>
    <summary>Carousel</summary>
</details>

<details>
    <summary>Collapse</summary>
</details>

<details>
    <summary>Dropdowns</summary>
</details>

<details>
    <summary>Forms</summary>
</details>


<details>
    <summary>Input group</summary>
</details>

<details>
    <summary>Jumbotron</summary>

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
- content (default slot)
</details>

<details>
    <summary>List group</summary>

```blade
@component('bootstrap-components::list-group', ['items' => ['foo', 'bar', 'baz']])
    <li class="list-group-item">Some more <strong>complex</strong> html items</li>
@endcomponent
```
Arguments:
- class
- items

Slots:
- extra items (default slot)
</details>

<details>
    <summary>Navs</summary>
</details>

<details>
    <summary>Navbar</summary>
</details>

<details>
    <summary>Pagination</summary>

```blade
@component('bootstrap-components::pagination', ['pagination' => ['Home' => '/home', 'About' => '/about']) 
    // Slot
@endcomponent
```
Arguments:
- class
- pagination

Slots:
- extra content / items (default slot)
</details>


<details>
    <summary>Progressbar</summary>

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
</details>

<details>
    <summary>Modal</summary>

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
</details>