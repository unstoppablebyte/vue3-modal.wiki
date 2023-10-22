## Install

npm
```shell
npm i -S vue3-modal-dialog
```

## Usage

```javascript
// import and use
import 'vue3-ios-picker/dist/ios-picker.css';
import IosPicker from 'vue-ios-picker';

import YourComponent from './YourComponent.vue';

const app = createApp(YourComponent);
app.use(IosPicker);
...
// in your template
<ios-picker ref="ios-picker" :configuration="data" @update="onUpdateData(selectedGroupIndex, selectedListIndex, selectedValue)" />
```

## props

| name                       | type       |  default      | explain                          |
| :------------------------- | :--------- | :------------ | :------------------------------- |
| `configuration`            | `Array`    | []            | IosPicker initial data configuration array of objects |

## configuration
```
[
    {
        currentIndex: 0, // Current index of current group's list
        flex: 1, // Group weights in parent width 1..12
        list: ['item 1', 'item 2'], // List of the group
        onClick: function (currentGroupIndex, selectedItemIndex) {}, // Click event on the middle layer of this group, pass two arguments, this group index currentGroupIndex and selected item index selectedItemIndex of this group
        textAlign: 'center', // left center or right in item block
        className: 'some class name', // Your custom class name for this group
        // DIVIDER
        divider: true, // If it is true, then onClick, list, and currentIndex will be not used
        text: 'Some text', // Just used when divider is true
    }
]
```

## events
| name                 | arguments   | explain                         |
| :------------------- | :---------- | :------------------------------ |
| update               | selectedGroupIndex | the index from selected group |
|                      | selectedItemIndex  | the selected item index from group list |
|                      | selectedValue      | the selected item value |
|                      | newConfiguration   | gives your configuration with updated currentIndex on the current group |
