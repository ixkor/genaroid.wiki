## Why you should use Genaroid?
Currently we have two way to simplify code throught annotations: reflection and annotation processing. The reflection is simple way but it works in run time, so it works slow. The annotation processing works in compile time and do not decrease perfomance in run time. With annotation processing we can generate any Java code and even change existing code! The first feature (generate new classes) actively used by many popular libraries (such as [AndroidAnnotations](https://github.com/excilys/androidannotations) or [BetterKnife](https://github.com/JakeWharton/butterknife)). But unfortunately don't know any libraries that use the second feature (change existing classes). As result these libraries cann't work with private class members and user must use generated classes instead of originals.

The Genaroid library should fix this.

## Available Annotations
* @ViewById - inject view to Activity, Fragment or other object field;
* @InstanceState - save and restore a field value when Activity or Fragment were recreated;
* @BuilderParam - add a field to Activity or Fragment builder;
* @GBaseActivity - init base Activity to use Genaroid;
* @GBaseFragment - init base Fragment to use Genaroid;