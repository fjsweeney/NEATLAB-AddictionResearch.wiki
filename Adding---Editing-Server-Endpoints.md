What is an endpoint? An endpoint is a function on your server that you expose via a URL to be remotely invoked.  It's as simple as that.  Let's look at how you can add or edit an endpoint of your own to the server.

## Creating an endpoint
Look in /dashboard/python_server/polls/urls.py.

This is the main entry point into our routing system.  You will see a `urlpatterns` dictionary which contains numerous calls to the `path` function.  These are our endpoints.  `path` accepts 3 parameters that we need to worry about: the public url, the method to call when that url is hit, and a "name" that we can use to reference this endpoint easily throughout our django app.

In order to make a new endpoint, simply add a new call to `path` with your desired parameters.
