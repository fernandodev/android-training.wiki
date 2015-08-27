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
## Fragments?
## Views
## The Android Manifest file
## Exercises
## Exercises for Zoombies