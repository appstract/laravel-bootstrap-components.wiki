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

Slots:
- Message (default slot)
</details>

<details>
    <summary>Badge</summary>

```blade
@component('bootstrap-components::badge', ['severity' => 'danger', 'pill' => true])
    This is the badge text
@endcomponent
```
</details>

<details>
    <summary>Breadcrumb</summary>

```blade
@component('bootstrap-components::breadcrumb')
    // Breadcrumbs
@endcomponent
```
</details>

<details>
    <summary>Button group</summary>

```blade
@component('bootstrap-components::button-group')
  <button type="button" class="btn btn-secondary">First button</button>
  <button type="button" class="btn btn-secondary">Second button</button>
@endcomponent
```

Arguments:
- class

Slots:
- content (default slot)
</details>

<details>
    <summary>Cards</summary>

```blade
@component('bootstrap-components::card')
    @slot('header', 'Heading text')
    @slot('footer', 'Footer text')
    
    <img class="card-img-top" src="/image.jpg" alt="Image">
    <div class="card-block">
        <h4 class="card-title">Card Title</h4>
        <p class="card-text">This is the card text</p>
        <a href="#" class="btn btn-primary">Go somewhere</a>
    </div>
@endcomponent
```
</details>

<details>
    <summary>Carousel</summary>

```blade
@component('bootstrap-components::card')
   // Carousel
@endcomponent
```
</details>

<details>
    <summary>Collapse</summary>
</details>

<details>
    <summary>Dropdowns</summary>
</details>

<details>
    <summary>Forms</summary>

```blade
 @component('bootstrap-components::form', ['fields' => 
     [
         'name' => ['type' => 'text', 'name' => 'name', 'label' => 'Name', 'placeholder' => 'your name'],
         'email' => [
               'type' => 'email', 
               'name' => 'email', 
               'label' => 'Email', 
               'placeholder' => 'your email', 
               'small' => 'We will never share your email with anyone else.'],
     ]])
@endcomponent
```
</details>


<details>
  <summary>Input group</summary>

```blade
@component('bootstrap-components::input-group', ['size' => 'md', 'side' => 'right'])
    @slot('addon')
        @
    @endslot

    @slot('placeholder')
        username
    @endslot
@endcomponent
```
Arguments:
- size => sm / md / lg (required)
- side => left / right (required)
- class

Slots:
- addon
- placeholder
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
@component('bootstrap-components::pagination', ['pagination' => ['1' => '?page=1', '2' => '?page=2']]) 
    // Slot
@endcomponent
```
Arguments:
- class
- pagination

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

    @slot('footer')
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

<details>
    <summary>Figure</summary>

```blade
@component('bootstrap-components::figure')
    <img src="/image.png">

    @slot('caption')
        This is the caption.
    @endslot
@endcomponent
```
Arguments:
- class

Slots:
- caption
</details>

<details>
    <summary>Table</summary>

```blade
@component('bootstrap-components::table')
    <tbody>
        <tr>
            <td>Content<td>
        </tr>
    <tbody>
@endcomponent
```
Arguments:
- class

Slots:
- table (default slot)
</details>