# Phone Input

This plugin creates an input group with a dropdown of regions supported by the bundled numbering plans.

See the [changelog](CHANGELOG.md) for release history.

It supports Bootstrap 4.6.2 and Bootstrap 5 with jQuery 3.7.1 or later in the 3.x series. Load the matching Bootstrap CSS and JavaScript bundle, which includes Popper.

## Installation

### manual

Download and include the script at the end of the body tag.

```html
<!--suppress HtmlUnknownTarget -->
<script src="path/to/jquery.bsPhone.min.js"></script>
```

### composer

via command

```shell
composer require "webcito/bs-phone-input:^1.1"
```

via composer.json

```json
{
  "require": {
    "webcito/bs-phone-input": "^1.1"
  }
}
```

## Usage

All inputs with `data-bs-toggle="phone"` or `data-toggle="phone"` are initialized automatically. Use either attribute with either Bootstrap version.

```html
<input type="tel" value="+49123456789" data-bs-toggle="phone" id="example">

<!-- Load jQuery first, followed by the Bootstrap bundle and then the plugin. -->
<script src="dist/jquery.bsPhone.min.js"></script>
```

The plugin bundles `libphonenumber-js` with full (`max`) numbering-plan metadata. The original input contains the canonical E.164 value (for example, `+4930123456`) only while the visible value is valid. Invalid non-empty input blocks normal form submission and leaves the original value empty. Empty required inputs are checked by the visible field. Validate submitted phone numbers on the server as well. The bundled library license is included in `dist/THIRD_PARTY_LICENSES.md`.

The field accepts national and international numbers, including spaces and common formatting punctuation. It validates the full input and rejects extensions because the stored E.164 value contains only the phone number.

The visible field receives Bootstrap's `is-valid` or `is-invalid` class as it is validated. Empty fields have neither class until a number is entered.

Bootstrap 5 floating labels are supported when the phone input is a direct child of `.form-floating` and has a sibling `<label>`.

```html
<div class="form-floating">
    <input type="tel" id="phone" placeholder=" " data-bs-toggle="phone">
    <label for="phone">Phone number</label>
</div>
```

Use `$('#example').bsPhone('isValid')` to check the current field. A `bsPhone:validityChange` event is emitted on each validation with `(event, isValid, e164Value)`. To clear the field, use `$('#example').bsPhone('val', '')`.

## Options

| property          | data-attribute              | type       | default                        | desc                                                                                                              |
|-------------------|-----------------------------|------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------|
| default           | [data-default]              | `string`   | `de`                           | *ISO code of the preselected country. If it is unavailable, the first available country is selected.* |
| showFlags         | [data-show-flags]           | `boolean`  | `true`                         | *Show country flags in the selector and selected country. Set `data-show-flags="false"` to hide them. Flags load as images from [Flagpedia's CDN](https://flagpedia.net/download/api).* |
| limitedCountries  | [data-limited-countries]    | `array`    | `[]`                           | *ISO codes to show in the selector, for example `data-limited-countries='["de","at"]'`. The full list is used if no codes match. International numbers from other countries can still be entered.* |
| inputGroupClasses | [data-input-group-classes]  | `string`   | `mb-3`                         | *The CSS classes are set to the parent element (.input-group)*                                                    |
| dropDownClasses   | [data-drop-down-classes]    | `string`   | `btn btn-outline-secondary`    | *The CSS classes are set to the DropDown button*                                                                  |
| dropDownMaxHeight | [data-drop-down-max-height] | `string`   | `50vh`                         | *CSS property for the height of the scrollable area in the DropDown menu*                                         |
| inputClasses      | [data-input-classes]        | `string`   | `border-secondary rounded-end` | *Additional CSS classes for the input field. Bootstrap 4 uses `rounded-right` in the default.* |

## Methods

Methods are called as follows

```js
$('input').bsPhone('method', param);
```

| method            | example                                                   | description                 |
|-------------------|-----------------------------------------------------------|-----------------------------|
| `'val'`           | `$('#example').bsPhone('val', '+49123456789');`             | Sets the value of the input |
| `'val'`           | `$('#example').bsPhone('val');` or `$('#example').val();` | Get the value of the input  |
| `'isValid'`       | `$('#example').bsPhone('isValid');`                         | Returns whether the current number is valid |
