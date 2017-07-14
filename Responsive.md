#Responsive#

Responsive design techniques should be employed to ensure that we build a flexible experience that looks good at all reasonable viewport sizes.

##Mobile first##
- Make sure your pages are mobile-friendly and touch zooming is enabled, by using the following tag in the head:

		<meta name="viewport" content="width=device-width, initial-scale=1">

- Design for mobile first, and organize your UI code accordingly.
- Only load the relevant resources that are required for the rendering the page within the (visible) view port.  Use lazy-load techniques sparingly.

##Layout##
- By default use fluid styles and add break point specific styles when layout changes significantly. [See Philips specific breakpoints]().

- Consider using a responsive CSS grid system, that eases handling of fluid and/or break-point specific layouts. [See Philips specific CSS grid system]().

##Responsive images##

Images needs to be fluid and adaptive. For each break point an optimized resolution of the image needs to be delivered. This will increase performance, as lower resolution images can be delivered to for example mobile devices.

As of 2016, browser support for the **picture** element is wide enough to use it in production, no longer requiring a solution like Picturefill. For the few browsers that do not support the picture element, the fallback image in the img tag will be loaded.

    <picture data-picture>  
        <source srcset="/path/lumify-desktop-l.jpg" media="(min-width: 961px)">
        <source srcset="/path/lumify-desktop-m.jpg" media="(min-width: 701px)">
        <source srcset="/path/lumify-mobile-s.jpg" media="(min-width: 451px)">
        <source srcset="/path/lumify-mobile-xs.jpg" media="">
        <img src="/path/lumify-desktop-l.jpg" alt="Lumify: App-based ultrasound" title="">
    </picture>


##Feature detection##
- Use feature detection over using browser sniffing techniques. [Modernizr](http://modernizr.com/) is the preferred plugin that allows detecion using Javascript and CSS hooks.
- Use CSS conditional classes techniques in order to support old IE versions.

	HTML

		<!-- Sample using CSS classes on HTML root element, but can be applied to any HTML element -->

		<!--[if IE 8]>
		<html class="ie8 "><![endif]-->
		<!--[if IE 9]>
		<html class="ie9 "><![endif]-->
		<!--[if (gt IE 9)|!(IE)]><!-->
		<html class="non-ie">
		<!--<![endif]-->

	CSS

		/* Default body text color black */
		body {
			color: black;
		}

		/* IE8: body text color red */
		.ie8 body {
			color: red;
		}


