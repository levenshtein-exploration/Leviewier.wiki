The header javascript create a tsv file list that can be load.

When the select DOM object called "_experiment_" is modified, the corresponding tsv file is downloaded and parsed.
The result is send by an event called _data_loaded_ raised from the _experiment_ selector.
The event object have an attribute called _data_.
This attribute is an array if array where the first level correspond to each line in the tsv file and the second each column.

Here is an example to listen for data change :
```javascript
  var exp = document.getElementFromId("experiment");
  exp.addEventListener("data_loaded", function(event) {
    for (let row of event.data) {
      console.log(row);
    }
  });
```