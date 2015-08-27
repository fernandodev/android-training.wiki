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

Fragments have similar lifecycle with Activity but see `onAttach` ... TODO

![](http://developer.android.com/images/fragment_lifecycle.png)

the most known example is the `Drawer` menu, but for studying purposes I'll skip it and show a simple sample:

### Fragment Sample

For more information, you should read: [Fragments Guide](https://github.com/codepath/android_guides/wiki/Creating-and-Using-Fragments)

## Views
## The Android Manifest file
## Exercises
## Exercises for Zoombies