# Form
This subsection explain how to write a complex form in the application. There are 2 ways to keep track of the data of a form.

1. Using useState:
This is the easiest way and generally useful when the form is very small (i.e. around 5 input fields). If this method is used, then a handleSubmit function should be implemented in a separate file.
2. Using redux-form:
* This method is more complex but does the job. The implementation was strongly inspired by the [documentation](https://redux-form.com/8.2.2/docs/gettingstarted.md/) . In the src/index.js, you can find the form object inside the rootReducer. This form object is the redux element for the redux-form. 
* To create complex form with the redux-form, you have to create a JSON object which will then be sent to the InputMapper component. Each input field (JSON element) should have an elementType that will be mapped in the switch-case of the InputMapper component. Those component can either be base component (i.e. textfield,radio,select) or more complex (AutocompleteTable). The base component can be found in the src/UI/MaterialUI.

For a an example of a complex form, you can see src/containers/Profile/Profile.js