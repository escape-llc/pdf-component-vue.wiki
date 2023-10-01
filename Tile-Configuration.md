To display a fixed number of tiles, you must set the `tileConfiguration` prop to an instance of `TileConfiguration`.  Otherwise, the component displays all the (non-COLD) pages.

There are two orderings: row and column major.  The major dimension may be `auto` meaning it will simply number all elements presented.

See Demo 2 for an example of a 6-up layout with paging.  We set up a 2 row by 3 column grid in row-major order.