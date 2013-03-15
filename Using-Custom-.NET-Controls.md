## Using custom .NET controls
```c#
var binda = new Binder();
binda.AddRegistration(typeof(PersonControl), "FirstName");
binda.Bind(myObject, myForm);
```