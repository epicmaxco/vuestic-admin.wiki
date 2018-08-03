```html
<vuestic-card title-on-image
              overlay
              image="https://picsum.photos/300/200/?image=1043">
  <template slot="title">
    {{ $t('cards.title.overlayAndTextOnImage') }}
  </template>
  {{ $t('cards.contentText') }}
  <p class="pt-3 mb-0">
    <a class="pr-2 card-link-secondary" href="#">
      {{ $t('cards.link.secondaryAction') }}
    </a>
  </p>
</vuestic-card>
```

**Props**
* `image` - String - image url
* `imageAlt` - String - text, that placed in image area, when image is loading or can't be loaded
* `stripe` - String - color of line above the title image
* `titleOnImage` - Boolean - moves text on top of image.
* `overlay` - Boolean - shows darkish overlay on top of your image. Works only with `title-on-image`. Needed for [light images](https://i.imgur.com/V8mNM98.png) to keep text readable.
* `theme` - String - color of card background

**Slots**
* `title` - card title
* `''(default)` - card body 

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/ui/modals)