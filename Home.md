## Available Annotations
* [@ViewById](#viewbyid) - inject view to Activity, Fragment or other object field;
* [@InstanceState](#instancestate) - save and restore a field value when Activity or Fragment were recreated;
* [@BuilderParam](#builderparam) - add a field to Activity or Fragment builder;
* [@GActivity](#gactivity);
* [@GFragment](#gfragment);

## @ViewById
The `@ViewById` annotation indicates that an activity field should be bound with the corresponding View component from the layout. It is the same as calling the [findViewById()](http://developer.android.com/reference/android/app/Activity.html#findViewById%28int%29) method. The view id must be set in the annotation parameter, ie `@ViewById(R.id.myTextView)`.

Usage example:
```java
public class MyActivity extends Activity {
    @ViewById(R.id.labelView)
    private TextView labelView;
}
```

## Why you should use Genaroid?
Currently we have two way to simplify code throught annotations: reflection and annotation processing. The reflection is simple way but it works in run time, so it works slow. The annotation processing works in compile time and do not decrease perfomance in run time. With annotation processing we can generate any Java code and even change existing code! The first feature (generate new classes) actively used by many popular libraries (such as [AndroidAnnotations](https://github.com/excilys/androidannotations) or [BetterKnife](https://github.com/JakeWharton/butterknife)). But unfortunately don't know any libraries that use the second feature (change existing classes). As result these libraries cann't work with private class members and user must use generated classes instead of originals.

The Genaroid library should fix this.