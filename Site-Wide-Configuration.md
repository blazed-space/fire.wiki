## Table of Contents
1. [Installing](https://github.com/blazed-space/fire/wiki)
2. Site-Wide Configuration
3. [Create Controllers](https://github.com/blazed-space/fire/wiki/Create-Controllers)
4. [Create Views & Routes](https://github.com/blazed-space/fire/wiki/Create-Views-&-Routes)
5. [Advanced Routing](https://github.com/blazed-space/fire/wiki/Advanced-Routing)

---

# Get Started
Now that you have installed Fire for HTML5, its time to setup your site. Copy the contents of "[assets/js/site.blz.js](https://github.com/blazed-space/fire/blob/main/assets/js/site.blz.js)" to your javascript folder, or you can build one from scratch, following the guide below.

## Building site.blz.js From Scratch
1. Create the "siteConfig" variable. This variable will hold all your global site configuration.
```js
const siteConfig = {};
```
2. Inside "siteConfig", define the following properties:
	* **siteTitle** - Text title of the website.
	* **website** - CNAME and domain of root website, omit "https://" and trailing slash (ex: www.example.com).
	* **icon** - Image to use as favicon.
	* **twitter** - Site's (or company's) Twitter handle (omit the "@" at symbol).
	* **fbAppId** - Site's Facebook App ID
	* **theme** - Hex for theme color of website (omit the pound "#" symbol).
	* **company** - Name of your company.
	* **motto** - Company's motto.
	* **nav** - Build these items into the nav bar.
	 * **text** - Link's inner text.
	 * **url** - Url of link.
	* **footer** - Build these items into the bottom of the page.
	 * **text** - Link's inner text.
	 * **url** - Url of link.
3. Create build_menu function, build_mobile_menu function, build_header function, build_content function, build_footer function.
	* **build_menu(config, page)** - Should return an HTML dom element representing the desktop navbar.
	* **build_mobile_menu(config, page)** - Should return an HTML dom element representing the mobile navbar.
	* **build_header(config, page)** - Should return an HTML dom element containing the desktop & mobile navbar.
	* **build_content(config, content)** - Should return an HTML dom element containing the main content for the page.
	* **build_footer(config)** - Should return an HTML dom element containing the footer section of the page.
4. Optionally include other configuration, such as "Firebase" config.


