Rails 4 apps use [Turbolinks](https://github.com/rails/turbolinks) by default. This means that links on the site don't trigger a full page load, instead AJAX is used to only refresh the \<body\> contents. 

With the Google Analytics tracker in place within the \<body\> each clicked link was being registered, how the new page path and title were not being set. What this meant was that for users with browsers that support Turbolinks the entry path and title were being used for every link visited.

The fix was to override the 'title', 'location' and 'page' properties when sending a Google analytics pageview event.

In the Google tracking location (within the Application Layout), instead of:

    ga('send', 'pageview');

We now do:

    var page_location = location.href.split('#')[0];
    var page_path = window.location.pathname; 
    ga('send', 'pageview', { "title": document.title, 
                             "location": page_location,
                             "page": page_path});