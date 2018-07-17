
Some links

https://github.com/predixdesignsystem/px-tooltip/blob/master/sass/px-tooltip.scss
https://www.predix-ui.com/#/css/visual/px-forms-design
https://polaris.shopify.com/design/spacing#navigation
https://github.com/material-components/material-components-web
https://github.com/material-components/material-components-web/blob/master/packages/mdc-theme/_mixins.scss
https://sass-lang.com/documentation/file.SASS_REFERENCE.html#each-multi-assign
http://www.carbondesignsystem.com/components/checkbox/code







# Design system and builder:


- [ ] https://www.predix-ui.com/#/elements/px-tooltip



# Component Code structure

- [ ] https://github.com/Shopify/polaris


# Design guide lines

- [ ] https://polaris.shopify.com/design/colors

- [ ]  Style Interaction https://polaris.shopify.com/design/interaction-states#section-styles

- [ ]  State Interaction https://polaris.shopify.com/design/interaction-states#section-designing-interaction-states


#  SASS

- [ ]  https://sass-lang.com/documentation/file.SASS_REFERENCE.html#each-multi-assign





### Create high reusable functions

```
@each $header, $size in (h1: 2em, h2: 1.5em, h3: 1.2em) {
  #{$header} {
    font-size: $size;
  }
}
```


=>


```
h1 {
  font-size: 2em; }
h2 {
  font-size: 1.5em; }
h3 {
  font-size: 1.2em; }
```



Include states
```
.my-custom-component-class {
  @include state(focused);

  /* Combined states */
  @include state(focused, selected);
  @include state(focused, subdued);
}
```


Composition: 

```
@mixin compound {
  @include highlighted-background;
  @include header-text;
}

@mixin highlighted-background { background-color: #fc0; }
@mixin header-text { font-size: 20px; }```