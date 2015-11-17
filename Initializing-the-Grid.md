To initialize a grid on your webpage, you must call the "create" function on the grid object and pass in your metadata object as well as the HTML element that should contain the grid. The HTML element you choose should be able to contain a Table as a child, but other than that, it doesn't really matter what type of element you set as the container. Because the grid runs on JQuery, you can pass either a basic HTML element, or a JQuery wrapped element; either way works.

Calling the "create" function:
    grid.create(gridMetaData, document.getElementById('gridContainer'));