## Available Annotations
* [@ViewById](#viewbyid) - inject view to Activity, Fragment or other object field;
* [@InstanceState](#instancestate) - save and restore a field value when Activity or Fragment were recreated;
* [@BuilderParam](#builderparam) - add a field to Activity or Fragment builder;
* [@GActivity and @GFragment](#gactivity-and-gfragment);

## @ViewById
The `@ViewById` annotation indicates that an activity field should be bound with the corresponding View component from the layout. It is the same as calling the [findViewById()](http://developer.android.com/reference/android/app/Activity.html#findViewById%28int%29) method. The view id must be set in the annotation parameter, ie `@ViewById(R.id.myTextView)`.

Usage example:
```java
public class MyActivity extends Activity {
    @ViewById(R.id.labelView)
    private TextView labelView;
}
```

## @InstanceState
You can save the instance state of your activity or fragment when it is destroyed by annotating your attributes :

```java
public class MyActivity extends Activity {
    @InstanceState
    private int someField;
}
```
The attributes values are automatically saved when the system call [onSaveInstanceState(Bundle)](http://developer.android.com/reference/android/app/Activity.html#onSaveInstanceState(android.os.Bundle)). All of those values are restored when [onCreate(Bundle)](http://developer.android.com/reference/android/app/Activity.html#onCreate(android.os.Bundle)) is called by the system.

## @BuilderParam
The `@BuilderParam` annotation indicates that an activity or fragment field should be injected with the corresponding [Extra](http://developer.android.com/reference/android/content/Intent.html#getExtras%28%29) from the [Intent](http://developer.android.com/reference/android/content/Intent.html) that was used to start the activity or [Fragment Arguments](http://developer.android.com/reference/android/app/Fragment.html#getArguments()).
You must add annotation `@GActivity` or `@GFragment` to class if you want use `@BuilderParam` in it.

Usage example:

```java
@GActivity
public class MyActivity extends Activity {
    @BuilderParam
    String defaultLogin;

    @BuilderParam(value = "defaultPassword", optional = true)
    String defaultPass;
}
```
If you do not provide any value for the `@BuilderParam` annotation, the name of the field will be used as key in a [Bundle](http://developer.android.com/reference/android/os/Bundle.html).

You can use the generated builder to pass field values:
```java
new MyActivityBuilder(this, "default login").defaultPass("default pass").start();
```
By default a field is considered requilred and it must be set in the builder constructor. But you can mark it as optional and Genaroid will append a setter method for it: `@BuilderParam(optional = true)`. The setter method in the generated builder will always have the same name as the argument. By default, the key used to bind the value is the field name, but you can change it by providing a value to the `@BuilderParam` annotation: `@BuilderParam("defaultPassword")`.

## @GActivity and @GFragment
Comming soon...