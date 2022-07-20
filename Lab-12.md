# 🖥 Lab 12: Fetch data from a network
Use Retrofit and OkHttp to load JSON data from a network api.

&nbsp;
## 📝 Objectives

1. Open `AndroidManifest.xml` and add `<uses-permission android:name="android.permission.INTERNET" />`

3. Create a new package named `network`

2. In the `network` package, create an interface named `StudyGuideService`

3. Add a method to `StudyGuideService` called `getTopics()` that is a suspending function and returns a `List<Topic>`

4. Add the following annotation to the `Topic` class: `@JsonClass(generateAdapter = true)`
    1. This annotation will indicate to Moshi that it should generate a Json adapter automatically
    2. Moshi is a serialization library that has strong support for Kotlin
    3. Using Moshi will help us deserialize network responses

4. We need to create an instance of `Retrofit.Builder` to generate a working network client
    1. Open `StudyGuideService.kt`
    2. Create a top-level property named `studyGuideService` and initialize it to `Retrofit.Builder().build()`
    3. Before the `.build()` call, add a call to `baseUrl(BuildConfig.STUDY_GUIDE_SERVICE_URL)`
    4. After setting the base url, add a json converter factory with `.addConverterFactory(MoshiConverterFactory.create())`

5. After calling `.build()` on `Retrofit.Builder`, create an instance of the `StudyGuideService` interface by calling `.create(StudyGuideService::class.java)`

6. Within the `init{}` of `StudyGuideViewModel`, replace the current implementation with one that uses the new Retrofit service to load the topics

&nbsp;
# 🖥 Lab 12 Hints: Fetch data from a network

&nbsp;
## 💡 Useful Resources
1. [Connecting to the internet](https://developer.android.com/training/basics/network-ops/connecting)
2. [Retrofit: A type-safe http client for Android and Java](https://square.github.io/retrofit/)
3. [Moshi](https://github.com/square/moshi/)

&nbsp
## 💡 How do I generate BuildConfig.STUDY_GUIDE_SERVICE_URL?
The `BuildConfig.STUDY_GUIDE_SERVICE_URL` property is generated based on the presence of a local Gradle property.
We don't just hardcode this value, because we want the url to be more secure to help avoid unwanted use.
The `app/build.gradle` file is already configured to generate this value if `STUDY_GUIDE_SERVICE_URL` is present in either the project's `gradle.properties` file or your user directory's `.gradle/gradle.properties` file.

If you are having trouble generating this value, make sure that the Gradle property is set.
It should look something like `STUDY_GUIDE_SERVICE_URL="<service url>"`
If you don't know what the URL should be, contact the instructor.

&nbsp
## 💡 How do I create an instance of StudyGuideService using Retrofit?
```kotlin
val studyGuideService = Retrofit.Builder()
  .baseUrl(BuildConfig.STUDY_GUIDE_SERVICE_URL)
  .addConverterFactory(MoshiConverterFactory.create())
  .build()
  .create(StudyGuideService::class.java)
```