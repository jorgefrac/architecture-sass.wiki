## Function REM
```scss
$baseFontSize : 16;

@function _rem($pixels, $context: $baseFontSize) {
  @if (unitless($pixels)) {
    $pixels: $pixels * 1px;
  }

  @if (unitless($context)) {
    $context: $context * 1px;
  }

  @return $pixels / $context * 1rem;
}
```

## Call function

```css
.class{
 font-size: _rem(38);
}
```