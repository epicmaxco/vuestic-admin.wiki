## Components

* **va-file-upload**
* **va-file-upload-list**
* **va-file-upload-list-item**
* **va-file-upload-gallery-item**
* **va-file-upload-single-item**
* **va-file-upload-undo**

# va-file-upload

```html
<va-file-upload 
 type="gallery"
 dropzone
 v-model="advancedGallery"
/>
```

### Props
* `type` - String (default: `list`) - defines the view (`list`, `gallery` or `single`) and number of uploaded files. 
* `fileTypes` - String - types of files, that are accepted for upload
* `dropzone` - Boolean - shows, if it possible to use drag-n-drop in file upload
* `value` - Array - all uploaded files.

# va-file-upload-list

# va-file-upload-list-item

# va-file-upload-gallery-item

# va-file-upload-single-item

# va-file-upload-undo

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/ui/file-upload)