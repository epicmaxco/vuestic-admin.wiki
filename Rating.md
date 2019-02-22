## Components

Rating is composed of 2 components:
* **VaRating** *
* **VaRatingItem** *

Let's break them apart: 

### VaRating
```html
 <va-rating
        :max="6"
        size="30px"
        color="red"
        emptyIcon="fa fa-star-o"
        halfIcon="fa fa-star-half-full"
        v-model="value"
 />
```

**Props**
* `icon`
* `halfIcon`
* `halves`
* `emptyIcon`
* `value`
* `readonly`
* `disabled`
* `numbers`
* `max`
* `size`
* `color`