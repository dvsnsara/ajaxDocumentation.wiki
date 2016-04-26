Presentation: http://slides.com/bwm140030/deck#/


AJAX 
Asynchronous JavaScript and XML
It’s a set of techniques for creating highly interactive websites and web apps 
It is NOT a technology, it’s a combo of several technologies 
Uses number of existing technologies together: HTML & CSS(std-based presentation), The Document Object Model(DOM)(dynamic display, interaction), XML & JSON (data interchange and manipulation), JS (binding it all together) and most importantly XMLHttpRequest (asynchronous data retrieval) 
Jesse James Garrett 
Allows web applications to make quick, incremental updates to the user interface without reloading the entire browser page, which makes the application faster and more responsive to user actions. 

Can make requests to the server without reloading the page 
Receive and work with data from the server

Documentation 
XMLHttpRequest: an API that provides client functionality for transferring data between a client and a server, provides an easy way to retrieve data without having to do a full page refresh--enables a web page to update just a part of the page without disrupting what the user is doing. var myRequest = new XMLHttpRequest(); 

Server-sent Events: with these it’s possible for a server to send new data to a web page at any time, by pushing messages to the web page. (Traditionally, a webpage has to send a request to the server to receive new data, the page has to request data from the server)

Sending and Receiving Binary Data: the responseType property of the XMLHttpRequest object can be set to change the expected response type from the server. Poss values: empty string, “arraybuffer”, “blob”, “document”, “json”, and “text”. 

XML: Extensible Markup Language: a general-purpose markup language for creating special-purpose markup languages. Primary purpose is to facilitate the sharing of data across different systems connected via the Internet 

JXON: lossless JavaScript XML Object Notation, defined by the representation of the JS object trees using XML (JSON)

Parsing and serializing XML 

XPath: XML Path Language, uses a non-XML syntax that provides a flexible way of addressing different parts of an XML document. Can be used to test addressed nodes within a document to determine whether they match a pattern or not 

FileReader API: lets web applications asynchronously(not occurring at the same time, having each operation started only after the preceding operation is completed) read the contents of files stored on the user’s computer

HTML in XMLHttpRequest:allows Web apps to obtain an HTML resource as a parsed DOM using XMLHttpRequest 

Who are the thought leaders on this topic?



Where did this topic originate? Who created or founded? http://www.slideshare.net/Nerdakos/ajax-for-dummies-and-not-only
Microsoft Outlook Web Access team implemented AJAX in 1998
Google maps and Gmail used it in 2005 
James Garrett wrote and article combining the techniques the google used making the term Ajax in 2005
W3C released first draft specification for the XMLHttpRequest object to create an official web standard in 2006 --W3C is the world wide web and the it creates the draft specifications that browsers like chrome have to implement 



Where can info be found about your topic, and what kind of info is it(exercises, forums, code, repos, etc)? 
https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started
Mozilla Developer Network 

Where should I use Ajax?
http://voidcanvas.com/should-i-use-ajax-if-yes-when-where-and-why/
Form validation so the user can get validations as they fill in the form rather than after submitting the entire form 
Light box (video or image filling the screen while dimming out the rest of the webpage) 
Filter (if you want to filter the search results or some other thing by date, alphabet, etc.)
Votes or rating (the entire page doesn’t want to be loaded for just one rating) 
Comments
Chatting 
When should I use Ajax?
You should not use Ajax just to use it. If you can do something without using Ajax then don’t use it. 
If the page weight is considerably heavy. If there is content that’s hidden and may never be seen and the page is already heavy then it would be okay to load the hidden content until the user requests it. 
*go further into when not to use ajax (jquery will give the answer) 
	https://learn.jquery.com/ajax/

XHR Properties 
http://www.tutorialspoint.com/ajax/ajax_in_action.htm
	Onreadystatechange
	readyState
		state=0-4. 0:request not initialized (before open() method), 1:request has been set up(after open() and before send()). 2:request has been sent(after send()), 3:request in process, 4:request is completed
	responseText 
	responseXML
	Status 
	statusText

PRESENTATION 

Introduce the problem it solves and for which audience members. 
	In the past, webpages required reloading to update their content. For example, when one was checking email, users had to manually reload their inbox to check to see if they had new mail. When the user reloaded their inbox, the server had reconstruct the entire webpage, resending all the HTML, CSS, JavaScript, and the user’s email. Ideally the server should only have to send new messages, not the entire page. Now with the help of XHR, browsers can communicate with the server without requiring a page reload.  Ajax solves the problem of not having to reload the webpage every time a user action occurs. With Ajax, the web page can now make quick, incremental updates to the user interface without reloading the entire page, which makes the interface faster and more responsive. Ajax is a client side script that web developers can use to improve their website. 

What is the relevance is web design or web development?
	It is a set of techniques for creating highly interactive websites and web apps. It uses HTML and CSS for presentation, the DOM (Document Object Model) and JavaScript for dynamic display and interaction. It also uses XHR (XMLHttpRequest) to get data from the server. For example, a user clicks a button. In microseconds, the web page requests that data needed from the server. The server either has that data or not, if the server has the data, then that data is sent back to the web page and the action occurs. 

Where is this being used? What purpose does it serve?
	Ajax is being used in a variety of ways. 
Form validation so the user can get validations as they fill in the form rather than after submitting the entire form 
Light box (video or image filling the screen while dimming out the rest of the webpage) 
Filter (if you want to filter the search results or some other thing by date, alphabet, etc.)
Votes or rating (the entire page doesn’t want to be loaded for just one rating) 
Comments
Chatting 
Google Maps: a user can drag the entire map by using the mouse, rather than clicking a button 
Google Suggest: as you type into the search bar, google will give suggestions 
	
What is its future?
	Allowing Ajax to work across all domains. Right now, Ajax does not work across all domains. A webpage loaded on example1.com is unable to make an Ajax request to example2.com because it would violate the same orgin policy. (The work around right now is that JSONP (Javascript Object Notation with Padding) uses <script> tags to load files containing arbitrary JS content and JSON from another domain.) Recently have implemented a technology called the Cross-Origin Resource Sharing that allows the Ajax requests to different domains.

	
When not to use Ajax. 
	Same Origin Policy: Ajax requests are limited to the same protocol, the same port, and the same domain as the page making the request. This limitation does not apply to the scripts that are loaded via jQuery’s Ajax methods. 