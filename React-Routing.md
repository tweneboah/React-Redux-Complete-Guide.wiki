# React Routing - Use v3-routing Repo

## Server-side-Rendering

* This uses the traditional a href to request a resources and this causes the entire Server to render
* Traditional routing is “Server-side routing”
* Clicking a  href link causes browser to request a new page & replace entire DOM
* Server decides what HTML to return based on URL requested, entire page refreshes

## Client-Side-Rendering

* It does not require loading new page from the server

## Disadavantages of client-side-rendering

* We don't get different url as we move around the page
* Since there is no history, the browser cannot determined which page we were so  we cannot use forward and back fucntions in the browser
* There is also no way to bookmark a page on the site because there is no a browsing history
* But with the help of react-router-dom we can achieve all these



