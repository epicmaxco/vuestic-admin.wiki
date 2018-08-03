Use nice profile card with photo, location and social links!
```html
<vuestic-profile-card :name="'Veronique Lee'" 
                      :location="'Malaga, Spain'" 
                      photoSource="http://i.imgur.com/NLrdqsk.png"
                      :social="{twitter: 'twitter.com', facebook: 'facebook.com', instagram: 'instagram.com'}">
</vuestic-profile-card>
```

**Props**
* `name` - String - name of user
* `location` - String - location
* `photoSource` - String - profile photo url
* `social` - Object - social link (profile card supports only `twitter`, `facebook` and `instagram` links)   

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/extra)