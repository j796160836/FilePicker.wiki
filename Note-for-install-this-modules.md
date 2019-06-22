# Note for install this modules

This FilePicker module using Jitpack for release

### Installations

1. Add it in your root build.gradle

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

2. Add dependency for your app module's build.gradle file.

```
dependencies {
    ...
    implementation 'com.github.j796160836:FilePicker:master_without_androidx-SNAPSHOT'
}
```

It will get latest commit.

3. Gradle can cache the SNAPSHOT builds.   
To keep ‘freshest’ version of the build, you may need to add these to your app module's build.gradle file:

```
configurations.all {
    resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
}
```

### Important Note

You must check your `merged manifest` to make sure your app or a library doesn't have WRITE_EXTERNAL_STORAGE with `android:maxSdkVersion`.
(This may various depends on your situations)

or add this line to override `android:maxSdkVersion`:

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:node="replace"/>
```

The WRITE_EXTERNAL_STORAGE permission with android:maxSdkVersion will cause crash or can't read files for specific case.

### Reference
- https://jitpack.io/docs/
- https://github.com/square/leakcanary/issues/984


