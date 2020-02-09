## Sources
- [MDN Sending Form Data](https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data)
- [Forms in HTML5](https://htmlreference.io/forms/)
- [Styling an HTML5 Form](https://www.youtube.com/playlist?list=PL4cUxeGkcC9g5_p_BVUGWykHfqx6bb7qK)

## HTML Forms

> An HTML form on a web page is nothing more than a convenient user-friendly way to configure an HTTP request to send data to a server. 

The `<form>` element defines how the data will be sent, and the most important attributes that help configure the request are `action` and `method`

`action` defines where the data gets sent, meaning the value must be a valid relative or absolute URL. If this isn't provided, the data will be sent to the page containing the form

How the data is sent is defined by the `method` attribute, the most common being `GET` and `POST`.

HTTP requests are never displayed to the user, so you'll need to use Chrome Dev Tools or Firefox Network Monitor if you want to see them. 

PHP creates global objects to access the data sent in the form.

> **PHP** (Hypertext Preprocessor) is a popular general-purpose server-side scripting language that is especially suited to web development.

The attribute `enctype` is useful for sending files with HTML forms. This attribute allows you to specify the value of the `Content-Type` HTTP header included in the request generated when the form is submitted.
