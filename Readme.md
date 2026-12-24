# RowReorder

RowReorder adds the ability for rows in a DataTable to be reordered through user interaction with the table (click and drag / touch and drag). Integration with Editor's multi-row editing feature is also available to update rows immediately. 


## Installation

The primary way to obtain RowReorder is to use the [DataTables download builder](https://datatables.net/download/) and select the "RowReorder" option, along with any other components (and styling) you want to use in your tables.

The download builder provides instructions for how to use the software via the [DataTables CDN](https://cdn.datatables.net), or via a package manager such as NPM ([`datatables.net-rowreorder`](https://www.npmjs.com/package/datatables.net-rowreorder)).

See the [documentation](https://datatables.net/manual/extensions/rowreorder/installation) for full details.


## Basic usage

RowReorder is initialised using the `rowReorder` option in the DataTables constructor - a simple boolean `true` will enable the feature. Further options can be specified using this option as an object - see the documentation for details.

Example:

```js
new DataTable('#myTable', {
    rowReorder: true
});
```


## Documentation / support

* [Documentation](https://datatables.net/extensions/rowreorder/)
* [DataTables support forums](http://datatables.net/forums)


## GitHub

If you fancy getting involved with the development of RowReorder and help make it better, please refer to its [GitHub repo](https://github.com/DataTables/RowReorder).

