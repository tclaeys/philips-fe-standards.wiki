# Performance

Webpages are getting more complex due to responsive webdesign, providing end-users a rich experience,  device/resolution agnostic, from a single code base. Therefore it's key to take performance into account directly from the start of a project, at the creative/design phase.

## Baseline
The baseline values are based on:
- First visit (un-cached)
- Real end user measurements (median)

KPI         | Value     | Description
------------|-----------|-------------
start-render| `<2`      | Time (in seconds) it takes to render the first pixel on the screen.
speed-index | `<3000`   | The speed index is the average time at which visible parts of the page are displayed.  It is expressed in milliseconds and dependent on size of the view port. 
page-load   | `<6`      | The time (in seconds) it takes the page to load completely (based on DOM page load fire event).
page-speed  | `>85`     | Page speed **desktop** analysis result number for good performance.


## Best practices
- Optimize your page for rendering and interactive state of content above-the-fold.
- Apply [14 rules for faster loading websites](http://stevesouders.com/hpws/rules.php).

## Tools
- [Webpagetest](http://www.webpagetest.org/)
- [Page speed](https://developers.google.com/speed/pagespeed/)
