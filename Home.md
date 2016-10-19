Welcome to the HTML-Data-Grid-Widget wiki!

The HTML Data Grid is a JQuery-dependent, table-based data grid. It currently supports paging, sorting, filtering, in-cell editing, reorderable columns, sortable columns, groupable columns, exporting the data as an excel file, and more. All paging, sorting, filtering, and editing can be handled on the server or on the client by the grid itself, or your own client-side application if you wish. In order to use the grid, you must include it the following files on your web page:
- grid.js or grid.min.js
- grid.min.css
- every image file in the /images directory
- jQuery 1.7 or higher

The files can be placed in any directory as long as they maintain the same relative locations with each other. The directories must mimic the same directory setup as the build directory in this repo.

The grid uses the singleton-module pattern, so only one 'instance' of the grid object is created, but it can support multiple grid widgets on the same page.

The grid distinguishes between server-side and client-side operations by inspecting the .dataSource property on the configuraton object passed to it when the "createGrid" function is called. If the .get attribute is present and is a function, that function is called whenever the grid is sorted, filtered, paged, page size increased/decreased, and any other operation that requires a page update. Otherwise, the grid assumes you want it to handle the above operations, in which case it has built in functionality to preform them.

**Continue to: [Initializing the Grid] (https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Initializing-the-Grid)**

**Or view the [Grid Configuration Page] (https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration)**