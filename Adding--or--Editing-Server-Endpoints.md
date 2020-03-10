What is an endpoint? An endpoint is a function on your server that you expose via a URL to be remotely invoked.  It's as simple as that.  Let's look at how you can add or edit an endpoint of your own to the server.

## Creating an endpoint
Look in /dashboard/python_server/polls/urls.py.

This is the main entry point into our routing system.  You will see a `urlpatterns` dictionary which contains numerous calls to the `path` function.  These are our endpoints.  `path` accepts 3 parameters that we need to worry about: the public url, the method to call when that url is hit, and a "name" that we can use to reference this endpoint easily throughout our django app.

In order to make a new endpoint, simply add a new call to `path` with your desired parameters.

## Send data from your html page to the endpoint
Look in /dashboard/python_server/polls/templates/polls/modelExecution/index.html

First off, the first thing you'll probably notice is that this isn't a normal html file.  You would be correct - they are actually [django templates](https://docs.djangoproject.com/en/3.0/ref/templates/language/).

Other then that, this is pretty much just a normal HTML `form`.  The important parts here are the `action` and `method` attributes.  The `action` can just point to the `name` of an endpoint (in urls.py).  If you are submitting a form, POST is the normal http request type to use, so specify that.  **NOTE**: You must include the `{% csrf_token %}` in the `form` body in order for the server to accept the request.

Each `input` element within the form has a `name` attribute.  Once the form is submitted, you can access these values from within your python method by referencing `request.POST['nameOfYourInput']`.  **MAKE SURE YOU SANITIZE USER INPUT BEFORE USING IT IN YOUR LOGIC!!** :)

For an example, see /dashboard/python_server/polls/modelExecution.py method modelExecutionPOST in order to see how the endpoint method handles the data that was submitted by the above form.

## Send data from your server to the html page
Look in /dashboard/python_server/polls/views.py

You can look at pretty much any method.  Essentially, you use the `render` function to specify the HTML page to render, along with the data to provide to it.  For example, `render(request, 'polls/register_success.html', context)` will send the contents of the `context` variable to the django html template /dashboard/python_server/polls/templates/polls/register_success.html, where you can access the data directly.

