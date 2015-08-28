## Extending application

You can customize and setup your application extending from `android.app.Application`. But to use your custom App you must declare it on `Android Manifest`

```java
public class MyApplication extends Application {

}
```

```xml
...
<application
      android:name=".MyApplication">
...
</application>
```

You must pay attention to the Application lifecycle:

```java
    /**
     * Called when the application is starting, before any activity, service,
     * or receiver objects (excluding content providers) have been created.
     * Implementations should be as quick as possible (for example using 
     * lazy initialization of state) since the time spent in this function
     * directly impacts the performance of starting the first activity,
     * service, or receiver in a process.
     * If you override this method, be sure to call super.onCreate().
     */
    public void onCreate() {
    }

    /**
     * This method is for use in emulated process environments.  It will
     * never be called on a production Android device, where processes are
     * removed by simply killing them; no user code (including this callback)
     * is executed when doing so.
     */
    public void onTerminate() {
    }

    /**
     * Set the base context for this ContextWrapper.  All calls will then be
     * delegated to the base context.  Throws
     * IllegalStateException if a base context has already been set.
     * 
     * @param base The new base context for this wrapper.
     */
    protected void attachBaseContext(Context base) {
    }
```

### Example 1

Creating a custom thread exception handler:

```java
public class MyApplication extends Application {

  @Override
  public void onCreate() {
    super.onCreate();
    setupThreadExceptionHandler();
  }

  protected void setupThreadExceptionHandler() {
    final Thread.UncaughtExceptionHandler handler = Thread.getDefaultUncaughtExceptionHandler();
    Thread.setDefaultUncaughtExceptionHandler(new Thread.UncaughtExceptionHandler() {
      @Override
      public void uncaughtException(Thread thread, Throwable throwable) {
        Log.d("MyApplication", "Create your custom uncaughtException or feed someone else");
        if (handler != null)
          handler.uncaughtException(thread, throwable);
      }
    });
  }
}
```

Sometimes is useful to catch unhandled exceptions, like when you want to log these for fixing purpose.

### Example 2

Support more than 65k methods limitation

```java
public class MyApplication extends Application {

  @Override
  protected void attachBaseContext(Context base) {
    super.attachBaseContext(base);
    MultiDex.install(this);
  }
}
```

Do you see it? `attachBaseContext` is called before `onCreate` method. So for supporting multidex library you need to _install_ it _asap_.

So what did learned about custom applications?

## What is an activity?

> An Activity is an application component that provides a screen with which users can interact in order to do something (https://developer.android.com/guide/components/activities.html)

See an activity as a small piece of application. It's a complex component that must be used to handle other small ui components such as `Fragments`.

The most important thing to know about activities are

![](https://developer.android.com/images/activity_lifecycle.png)

Whom to extend? Nowadays from `android.support.v7.app.AppCompatActivity`. You must include `compile 'com.android.support:appcompat-v7:+'` in your `build.gradle` file.

```java
public class MyActivity extends AppCompatActivity {
}
```

`AppCompatActivity` adds support to the new ui components from `Lollipop` such as toolbar. Actually you must prefer to use `AppCompat` that improves more compatibility. (See as abandon the old `actionbar` way)

And finally, understanding [ui thread cycle](https://developer.android.com/reference/android/app/Activity.html#runOnUiThread(java.lang.Runnable)) to avoid common mistakes

`public final void runOnUiThread (Runnable action)`

As documentation says

> Runs the specified action on the UI thread. If the current thread is the UI thread, then the action is executed immediately. If the current thread is not the UI thread, the action is posted to the event queue of the UI thread.

So code are as part of ui updating must be executed on ui thread. (Else it just cannot showed or worst crashing the app)

## Fragments?

Fragments must be used for UI handling. But what is it? They are a small portion of an activity. So they can't exist independently.

So the point is basically use activity to handle a few fragments from that app context (Don't misunderstand with `android.app.Context` :P)

### Lifecycle

Fragments have similar lifecycle with Activity. They start during `onAttach` and ends the cycle with `onDetach`.

![](http://developer.android.com/images/fragment_lifecycle.png)

The most known example is the `Drawer` menu, but for studying purposes I'll skip it and show a simple sample:

### Fragment Sample

See the [sample](https://github.com/fernandodev/android-training/tree/master/samples/FragmentSample)

Look that

```java
  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    container = findViewById(R.id.container);

    getSupportFragmentManager().beginTransaction()
        .replace(R.id.container, HelloFragment.newInstance("Hello World"))
        .commit();
  }
```

The main point is how to attach a fragment to Activity. First there are two options for Fragment, one from current SDK version and second (the most appropriated form) from Support Library. So, the _FragmentManager_ handles dynamically it. There are many types of transaction but for a while `replace` is the most important to understand.

You mustn't instiate Fragments via Java constructors because they must be restored and once time instantiated you wouldn't recover initialisations from constructor. So the strategy is to use `Bundle` and create a custom instantiation method `newInstance`.

```java
public class HelloFragment extends Fragment {

  TextView mMessage;

  String message;

  public static HelloFragment newInstance(String message) {

    Bundle args = new Bundle();
    args.putString("fragment.message", message);

    HelloFragment fragment = new HelloFragment();
    fragment.setArguments(args);

    return fragment;
  }

  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    Bundle arguments = getArguments();
    message = arguments.getString("fragment.message");
  }

  @Nullable
  @Override
  public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
    return inflater.inflate(R.layout.fragment_hello, container, false);
  }

  @Override
  public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);
    mMessage = (TextView) view.findViewById(R.id.message);
    mMessage.setText(message);
  }
}
```

* For more information, you should read: 

1. [Fragments Guide](https://github.com/codepath/android_guides/wiki/Creating-and-Using-Fragments)
2. [Fragment Doc](http://developer.android.com/guide/components/fragments.html)

## Views

First take a look on [Supporting Multiple Screens](http://developer.android.com/guide/practices/screens_support.html). 

You create views in Android following containers concept. There are 2 basic layouts: 

```java
RelativeLayout
LinearLayout
```

See [how to correct name your views (`layouts`) resources](https://github.com/futurice/android-best-practices#resources)

Relative Layouts as the name suggests provides elements positioning in relation to another or to the view corners. If its you can create with a little freedom complex views.

For Linear Layouts the rule is basically positioning views following an orientation: (`vertical`, `horizontal`).

You are free to couple and add sublayouts (containers of containers).

See that sample:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:orientation="vertical"
              android:layout_width="match_parent"
              android:layout_height="match_parent">

  <TextView
      android:id="@+id/message"
      android:textSize="32sp"
      android:textStyle="bold"
      android:gravity="center"
      android:layout_width="match_parent"
      android:layout_height="match_parent"/>
</LinearLayout>
```

* `android:id` provide an unique identification for each view in layout (So you can retrieve the references from your Java code such as Activities of Fragments)
* `android:layout_width`, `android:layout_height` define width and height (can be absolute or relative, but avoid when possible absolute values).

And finally you can reuse with some comfort your layouts:

1. `layout_title.xml`
2. `fragment_main_menu.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:orientation="vertical"
              android:layout_width="match_parent"
              android:layout_height="match_parent">

  <include layout="@layout/layout_title"/>
</LinearLayout>
```

### Accessing Views

After creating a view or *setting activity`s content* the unique way to retrieve view references from `xml` is to find them from their ids

```java
TextView textView = (TextView) view.findViewById(R.id.message);
```

Good reading:

1. [Layouts](http://developer.android.com/guide/topics/ui/declaring-layout.html)
2. [Layouts Guide](https://github.com/codepath/android_guides/wiki/Constructing-View-Layouts)
3. [Material](https://www.google.com/design/spec/material-design/introduction.html)

## The Android Manifest file

The manifest file describes your application and what it needs to work fine.

```xml
<?xml version="1.0" encoding="utf-8"?>

<manifest>

    <uses-permission />
    <permission />
    <permission-tree />
    <permission-group />
    <instrumentation />
    <uses-sdk />
    <uses-configuration />  
    <uses-feature />  
    <supports-screens />  
    <compatible-screens />  
    <supports-gl-texture />  

    <application>

        <activity>
            <intent-filter>
                <action />
                <category />
                <data />
            </intent-filter>
            <meta-data />
        </activity>

        <activity-alias>
            <intent-filter> . . . </intent-filter>
            <meta-data />
        </activity-alias>

        <service>
            <intent-filter> . . . </intent-filter>
            <meta-data/>
        </service>

        <receiver>
            <intent-filter> . . . </intent-filter>
            <meta-data />
        </receiver>

        <provider>
            <grant-uri-permission />
            <meta-data />
            <path-permission />
        </provider>

        <uses-library />

    </application>

</manifest>
```
* [Android Manifest](http://developer.android.com/guide/topics/manifest/manifest-intro.html)

## Exercises

1. Create an application and render the following view (see guideline):

![](https://raw.githubusercontent.com/fernandodev/android-training/master/images/2/mockup_1.png)

Use Activities, Fragments and do your best! (Pay attention to the colors scheme)

## Exercises for Zoombies

2. C'mon, let's do it functional? Show the login view and retrieve username, password when user click on sign in button. You may show value in an alert or just `Log.v` it.