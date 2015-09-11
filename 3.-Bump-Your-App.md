## Using external libs

It's preferred to use external libraries from Maven Central, like jcenter or maven central (oss sonatype). 

But where to found them? There is a site _cocoapods_ alike: [Android Arsenal](http://android-arsenal.com/). You can found popular libraries grouped by functionality. Another way is yo use a maven search like [Maven Search](http://search.maven.org). And finally by your hands over the internet :smile: 

See how to use gradle as dependency manager:

```grovy
android {
  ...

  defaultConfig {
    ...
    multiDexEnabled true
  }

  ...

  lintOptions {
    abortOnError false
    disable 'InvalidPackage'
  }
  packagingOptions {
    exclude 'META-INF/services/javax.annotation.processing.Processor'
    exclude 'META-INF/LICENSE'
    exclude 'META-INF/LICENSE.txt'
    exclude 'META-INF/NOTICE'
    exclude 'META-INF/NOTICE.txt'
    exclude 'META-INF/ASL2.0'
  }
}

dependencies {
  compile fileTree(dir: 'libs', include: ['*.jar'])
  compile 'com.android.support:multidex:1.0.1'
  compile 'com.android.support:support-v4:23.0.0'
  compile 'com.android.support:appcompat-v7:23.0.0'
  compile 'com.android.support:cardview-v7:23.0.0'
  compile 'com.google.android.gms:play-services:7.8.0'
  compile 'com.github.fernandodev.androidproperties:androidproperties:+'
  compile 'com.jakewharton:butterknife:7.0.1'
  compile 'com.github.fernandodev.daggerplay:daggerplay:+'
  compile 'com.afollestad:material-dialogs:0.+'
  compile 'com.squareup.picasso:picasso:2.+'
  compile 'com.mikepenz:iconics:1.+@aar'
  compile 'com.github.rey5137:material:1.2.1.6-SNAPSHOT'
  compile 'com.koushikdutta.ion:ion:2.+'
  compile 'com.squareup:otto:1.+'
  compile 'io.realm:realm-android:0.83.0-SNAPSHOT'
  compile 'org.apache.commons:commons-lang3:3.4'
  compile('com.crashlytics.sdk.android:crashlytics:2.5.1@aar') {
    transitive = true;
  }
  compile 'io.karim:materialtabs:2.0.2'
  compile 'com.rengwuxian.materialedittext:library:2.1.4'
  compile 'org.parceler:parceler-api:1.0.3'
  compile 'org.parceler:parceler:1.0.3'
}
```

Pay attention to:

1. `multiDexEnabled true`. It's common to pass over 65k methods.
2. Configure `lintOptions` (It can cancel your build)
3. Sometypes files in libs can conflict between them, so with `packagingOptions` you can avoid unnecessary files.
4. Finally you have to put your dependencies in `dependencies`. `compileTree` for folder, `compile` for provisioned libs and `compile project` for project folders.

Try to add some libs and use them in your project.

## Using internal libs

Super simple!

See the folder tree structure

```
MyProject
├─ projetcs
│  ├─ some-internal-library
├─ app
│  ├─ build.gradle
│  └─ proguard-rules.pro
├─ build.gradle
└─ settings.gradle
```

So, pay attention and follow steps:

1. `settings.gradle` will include all modules that gradle needs to include and build
2. `app/build.gradle` will include all internal modules

```
settings.gradle

include ':app', ':projects:some-internal-library'
```

and

```
app/build.gradle

dependencies {
  compile project(':projects:some-internal-library')
}
```

## When and how to use <file>.properties

Properties are useful resource asset that provides some values to configure your app. Hosts, log levels, specifics non sensitive tokens. 

ex.

```
config.properties

host=http://fortes.com.br/
schema_version=1 
log_level=3
```

There is a nice library that read `.properties` files:

[android-properties](android-properties)

## Why and how to use SharedPreferences

`SharedPreferences` is simple way to persist some user data in Android. Think it as a preferences cache. The main objective is to preserve state of some variables. Like settings.

You can create many `SharedPreferences`. Each one creates an xml file that stores key-value entry. 

Simple sample:

```java
public class Storage {
  public static final String PREFS_NAME = "USER_PREFS";
  public static final String PREFS_CACHED_NAME = "USER_CACHED_PREFS";

  Context mContext;

  private SharedPreferences settings;  //Must persist for each user
  private SharedPreferences cached;    //Must erased after changing user

  public Storage(Context context) {
    mContext = context;
    settings = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE);
    cached = context.getSharedPreferences(PREFS_CACHED_NAME, Context.MODE_PRIVATE);
  }

  public void removeUserPrefs() {
    cached.edit().clear().commit();
    settings.edit().clear().commit();
  }

  ...
}
```

When you pass `Context.MODE_PRIVATE` the preferences file will be created in the `private` app zone.