## Install

npm
```shell
npm i -S vue3-modal-dialog
```

## Usage

```javascript
// import and use
import 'vue3-modal-dialog/dist/modal.css';
import Modal from 'vue3-modal-dialog';

import YourComponent from './YourComponent.vue';

const app = createApp(YourComponent);
app.use(Modal);
...
// in your template
<modal :show="true" ...>
    Modal body
</modal>
```

## props

| name                       | type       |  default      | explain                          |
| :------------------------- | :--------- | :------------ | :------------------------------- |
| `show`                     | `Boolean`  | false         | Modal visibility                 |
| `type`                     | `String`   | small         | Modal size (small, medium, large, full-screen) |
| `title`                    | `String`   | Modal         | The title of the modal if custom head is not provided only |
| `headerClasses`            | `String,Array,Object` | null | Additional classes to modal header |
| `hideHeader`               | `Boolean`  | false         | If you dont need the header at all |
| `bodyClasses`              | `String,Array,Object` | null | Additional classes the modal body |
| `footerClasses`            | `String,Array,Object` | null | Additional classes the modal footer |
| `hideFooter`               | `Boolean`  | false         | If you dont need the footer at all |
| `closeOnOverlayClick`      | `Boolean`  | false         | If you need to enable/disable the modal overlay click |
| `closeOnEscape`            | `Boolean`  | false         | If you want to enable/disable closing the modal on press escape button |
| `lockHtmlScroll`           | `Boolean`  | false         | You you need when modal is opened/close to disable scroll on the html element |
| `transition`               | `String`   | fade          | The modal open/close transition. By default the transition css is not imported in the modal style and will only perform show/hide effect. to include the modal-transitions.css file.
| `modalClassName`           | `String`   | modal         | The modal general class. Example and default is 'modal' (modal, modal-dialog, modal-header, modal-body, modal-footer, ...etc) if you change to 'extra' for example all classes will be changed to (extra, extra-dialog, extra-header, extra-body, extra-footer, ...etc).

## transitions
```
import 'vue3-modal-dialog/dist/modal-transitions.css';
```

## events
| name                 | arguments   | explain                         |
| :------------------- | :---------- | :------------------------------ |
| close                | value       | A true/false value              |

## slots
| name                 | explain                         |
| :------------------- | :------------------------------ |
| default              | The default slot for the body
| header               | If you need to add custom components in your header |
| footer               | If you need to add custom components in your footer |

```vue
<modal>
    <template #header>
        Custom header
    </template>

    Modal body

    <template #footer>
        Custom footer
    </template>
</modal>
```
