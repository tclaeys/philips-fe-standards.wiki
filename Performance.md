# Web performance

In a **mobile-first** world, web performance is more important than ever. At least half of a typical web audience experiences the web on a mobile device, that may be underpowered or using relatively slow network connections. At the same time, users expect near-instant performance similar to what they experience in native mobile apps.

Delivering a user experience that meets these needs touches every aspect of the delivery process:

- *Design* (design with constraint)
- *Develop* (progressive rendering)
- *Run* (deliver web pages in optimized ways)

This article takes a deeper dive across various performance related topics. 

## The business case for web performance
A wide array of studies is available that establishes a strong relation between web performance and user retention. The worse the perceived performance of the web page is, the more visitors will leave without waiting for the page to load. Therefore, poor performance has a negative effect not only on users, also on businesses for losing potential conversions. 

A dedicated website is available that collects these studies: [WPOStats](https://wpostats.com/).

## Web performance tuning disciplines

If the starting point is a website that is not optimized for performance at all, the art of performance tuning can generally be outlined as follow:


### Basic optimization
Basic optimization focuses on simple, big wins that are typically easy to achieve. The 'hygience' factor of any web experience. Performance optimization in this area typically focuses on optimizing asset delivery:

- Minimize and/or compress assets 
- Cache assets
- Combine/bundle assets
- Making use of a CDN

Most of these optimizations can be achieved by simple web server configuration settings. Tools like Pagespeed and webpagetest.org are able to audit your web page and automatically output actionable advise on which areas of your web experience to optimize, and how.

Basic optimization is a **must-have** on any web page. 

### Render optimization
A more advanced category of performance optimization is render optimization. This discipline requires more (development) skill, is more situational, and more laboursome. 

Render optimization acknowledges that web pages do not load from nothing to fully rendered, with a wait time in between. Instead, web pages render **progressively** as browsers paint parts of a page already available to them. As a result, users may already get to read or experience parts of a web page before everything is fully loaded.

Render optimization typically focuses on rendering something useful to the user way before the entire page is loaded. Doing so will strongly influence perceived performance. This discipline requires a solid understanding of performance-friendly development techniques, and the way a browser works internally. 

Render optimization is highly recommended for every web page, and a **must-have** for web pages with a large mobile audience.

### Micro optimization
Micro optimization is a discipline that aims to achieve near-instant performance and smooth user experiences (60fps) that is on par with native applications. This discipline requires an extremely deep understanding of the internals of a browser. Micro optimizations are typically applied to app-like web experiences, including games, and offline experiences.  

Micro optimization is recommended for every web page, but only after implementing basic optimization and render optimization. Furthermore, this discipline requires highly specific skills that may not be within reach.

## Web performance metrics
The world of web performance management has a wide array of metrics each aiming to express the speed of a web page. There is no single metric that expresses total performance. Below are a few commonly used metrics.

### Page load
A classic metric that expresses the time it takes for a browser to completely download all assets on a page. Although still in use and offering *some* usable information, this metric should not be used as a main indicator of performance. The flaw of this metric is that it does not take into account the progressive rendering of a page between the start and end time. 

### Start Render 
Also called 'first paint'. The time by which the browser has painted the first pixel on screen. This number indicates how fast your page starts to render. If very high, it can given a clue about something blocking rendering. The limitation of this metric is that it does not indicate whether the first pixel painted is useful or meaningful to the user. 

### Speed Index
Contrary to the Start Render metric, which calculcates a single paint moment in time, Speed Index calculates render speed across a span of time. Given this better accuracy and the fact that it can be automatically calculated, makes this metric one of the leading metrics to understand web performance as seen from a user. However, Speed Index still has no clue over whether paint progress is meaningful, it only measures its speed.

### First meaningful paint
The most powerful metric to indicate perceived performance is the first meaningful paint. As 'meaningful' differs per page (rendering of a text, showing a product image, etc), this metric is typically manually inspected from a visual timeline of a page, as seen on webpagetest.org and tools like SpeedCurve.

### Other metrics
There are countless other metrics to watch such as page weight, CPU times, memory usage, and dozens more. Most of these metrics are considered secondary metrics. They are not leading indicators yet may help in troubleshooting specific performance problems. 

### Custom metrics
Modern browsers allow you to measure your own metrics, for example, to track when a 'buy' button becomes available on a page. This custom and specific events can be measured using the [User Timing API](https://www.w3.org/TR/user-timing/). Several tools like webpagetest.org and SpeedCurve will surface these custom metrics into their reports.

## Expressing web performance

Web performance is a complicated and confusing domain where accuracy in measurement and comparisons can only be achieved with enough information. For example, the following statements have no meaning:


> "This page is slow" 

> "In China, this page takes more than 5 seconds to load"

> "Our website is slow on mobile"

Each statement lacks vital information that would help in analyzing the problem. An example of a more complete statement would be:

> From Frankfurt, Germany, on July 10, 2017 9:10 AM, using Chrome 59 on a Nexus 6P on a 3G connection with a 1.6Mbps/0.8 Mbps 300ms, the start render time was 12.9s.

Statements on performance should always include the location, device/browser info, connection type, time of the measurement, and the metric in question. 

## Performance tuning goals

When is performance adequate? This question is largely answered by well documented [studies](http://www.webperformancetoday.com/2010/07/29/psychology-and-web-performance-some-quick-facts-and-ideas/) that map people's behaviors to specific wait times. Translated into performance metrics, below is fairly common performance target to strive for:



KPI         | Value     | Description
------------|-----------|-------------
start-render| `<2`      | Time (in seconds) it takes to render the first pixel on the screen.
speed-index | `<3000`   | The speed index is the average time at which visible parts of the page are displayed.  It is expressed in milliseconds and dependent on size of the view port. 
page-load   | `<6`      | The time (in seconds) it takes the page to load completely (based on DOM page load fire event).
page-speed  | `>85`     | Page speed **desktop** analysis result number for good performance.

The baseline values are based on:
- First visit (un-cached)
- Real end user measurements (median)


## Tools

Tools in the web performance domain are generally divided in two categories:

- **Synthetic testing**: Most web performance tool are synthetic. Rather than measuring actual users, the test is a simulation from an automated process. Using throttling and other clever techniques, a synthetic tool can get close to the real thing as seen by a user. Other advantages are the ability to run tests at will, and relatively stable numbers in the output.
- **Real User Monitoring**: Real User Monitoring (RUM) tools measure performance metrics from real-world user sessions, typically by injecting a small JavaScript into the page. Advantage of RUM is the real-world accuracy of the experience, yet it requires a lot of measurements to deal with the high fluctuation in numbers. 

Below is a brief overview of some popular tools used for web performance measurement:

### Local testing
The simplest way to measure performance is to use Chrome's inspector tools, which include a network tab, waterfall, film strip, device emulation mode, throttling and the ability to run a full performance audit (Lighthouse).

### Webpagetest.org
This public [website](http://www.webpagetest.org/) lets you submit any URL, after which a performance measurement process will capture many metrics, including a visual timeline of rendering, a full waterfall of assets downloaded, and more. Currently, this tool is seen as the de facto standard for web performance measurement. 

### Google PageSpeed

Google's PageSpeed insights tool allows for a quick scan of a web page's performance, and any problems found. Although it has been surpassed by webpagetest.org, it can still be a useful tool to get a quick impression.

- [Webpagetest](http://www.webpagetest.org/)
- [Page speed](https://developers.google.com/speed/pagespeed/)

### Lighthouse 
[Lighthouse](https://developers.google.com/web/tools/lighthouse/) can be seen as Google's successor to PageSpeed in that it offers a more comprehensive performance scan that focuses on modern metrics and best practises. Lighthouse is available as a browser extension until Chrome 59, as of Chrome 60, it will be built-in.

### SpeedCurve
A commercial test suite based on webpagetest.org that focuses on rendering performance and visualizing performance as seen from an end user's experience. SpeedCurve also offers a RUM product called LUX.

### mPulse
A commercial RUM tool by the Akamai company that captures performance metrics of real user sessions.

## Developing for web performance

Developing for fast performing web experiences is a vast discipline requiring specialized knowledge. Below are some key principles and guidelines:

- Optimize your page for rendering and interactive state of content above-the-fold.
- Apply [14 rules for faster loading websites](http://stevesouders.com/hpws/rules.php).
- Use HTML and CSS to render something meaningful as soon as possible before resorting to JavaScript
- Avoid heavy DOM manipulations or other techniques that require a browser to trigger many repaints.
- Regularly test the visual timeline of a page, preferably using real devices
- Use 'slow 3G' as a minimum test profile on which a page should have adequate performance.
- Embrace modern web standards such as the picture element and flexbox to quickly render elements.
- Use placeholders and background colors to quickly deliver legible results before all assets are downloaded
- Prioritize assets that are needed for rendering above the fold using the preload meta tag.
- Load assets that are not needed for above-the-fold painting in an asynchronous way, so that they do not block rendering
- Optimize asset delivery for HTTP/2