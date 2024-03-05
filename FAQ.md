# FAQ

## How do i reset the tabs toolbar back to top?

That is easy. Delete the 4 lines

```css
.header {
  top: auto !important;
  bottom: 0 !important;
}
```
in the file `/config/themes/custom-theme.yaml`.