Original: https://gist.github.com/Grandolf49/f79537436a467dac0baa9458a38290c5

<div>
  <p>
    <img align="left" src="https://user-images.githubusercontent.com/30969403/90332463-b4f45f00-dfda-11ea-990d-1815f38d3a0c.png" alt="gsoc_logo">
    <img align="right" src="https://user-images.githubusercontent.com/30969403/90332513-23392180-dfdb-11ea-95a0-f444d803d39b.png" alt="mifos_logo">
    <br>
  </p>
</div>
<br><br><br><br><br>

<!--<h1 id="gsoc-2020-the-mifos-initiative-developing-mifos-android-sdk" align="center">GSoC 2020 @ The Mifos Initiative | Mifos Android SDK</h1>-->

# GSoC 2020 @ The Mifos Initiative | Mifos Android SDK

This gist contains the details about [My GSoC '20 Project](https://summerofcode.withgoogle.com/projects/#6653682235473920) with [The Mifos Initiative](https://mifos.org/). During GSoC, I worked on architecting and developing the [Mifos Android SDK](https://github.com/openMF/mifos-android-sdk-arch), integrating Swagger Codegen in [Apache Fineract](https://github.com/apache/fineract) project and releasing the [Fineract Client API Library](https://github.com/openMF/fineract-client) for using it in Android Applications of Mifos. 

In all the Android Applications of Mifos, [android-client](https://github.com/openMF/android-client), [mifos-mobile](https://github.com/openMF/mifos-mobile), [mobile-wallet](https://github.com/openMF/mobile-wallet) there is a lot of repeated code which deals with interacting with the Fineract APIs. This can be optimized and be moved into a single library which can be just added as a dependency to the projects. This will save a lot of code and facilitate independent testing. In GSoC, I worked on implementing this.

## Goals of the Project
1. To develop an architecture of the Android SDK which serves the purpose of abstracting all the API calls and other things that an app developer should not be concerned about.
2. To provide extensive testing coverage for the SDK.
3. To decouple the android applications wherever possible in order to support module testing.
4. To integrate Swagger Codegen in Apache Fineract Project.
5. To release the library so that Android Applications can use it.

## Features
1. [Fineract Client Library](https://github.com/openMF/fineract-client) is released and can be added in the gradle dependency for Android Applications of Mifos.
2. All the API call implementations are abstracted from the developer. So the only concern of the developer is to request the data from SDK and update UI for the user.
3. Testing coverage will be provided in the SDK itself.
4. Authentication and User management will be handled by SDK.
5. The [Mifos Android SDK](https://github.com/openMF/mifos-android-sdk-arch) also contains a sample app module that demonstrates the usage of APIs from the library.

## Phase 1 - Project Development

During the initial discussions, we decided to build the SDK specifically for Android. So for the **1st Coding Period**, I was working on **[Mifos Android Architecture](https://github.com/openMF/mifos-android-sdk-arch)**. The project is purely written in **[Kotlin](https://kotlinlang.org/)**. Following are the components of the project:

### Core Module
  - **[Core Module](https://github.com/openMF/mifos-android-sdk-arch/tree/master/core)**
  - This is the main library module that was planned to be released.
  - Provides an interface to the user to consume Fineract 1.x APIs
  - Provides a simple interface to obtain the response of APIs in **Observable** or **LiveData** depending on the user.
  - Implemented the standard **MVVM Architecture** in the library as well.

### Functioning of Core Module
  - User is expected to obtain an instance of **[MifosSdk](https://github.com/openMF/mifos-android-sdk-arch/blob/master/core/src/main/java/org/mifos/core/MifosSdk.kt)**.
    - Eg. `var mifosSdk = MifosSdk.getInstance()`
  - The library is initialized implicity, right when the app is launched. **[ContentProvider](https://github.com/openMF/mifos-android-sdk-arch/blob/master/core/src/main/java/org/mifos/core/MifosSdkInitProvider.kt)** takes care of this. So user is not required to initialize library.
  - **[MifosSdk](https://github.com/openMF/mifos-android-sdk-arch/blob/master/core/src/main/java/org/mifos/core/MifosSdk.kt)** provides functions to obtain the **ViewModels** of the APIs.
  - **[ViewModels](https://github.com/openMF/mifos-android-sdk-arch/tree/master/core/src/main/java/org/mifos/core/viewmodels)** talk to the **Repositories** requesting it to get response from the APIs.
  - **[Repositories](https://github.com/openMF/mifos-android-sdk-arch/tree/master/core/src/main/java/org/mifos/core/repositories)** finally initiate API Calls through **[Services](https://github.com/openMF/mifos-android-sdk-arch/tree/master/core/src/main/java/org/mifos/core/services)** and return the response to the ViewModels.
  - **[Models](https://github.com/openMF/mifos-android-sdk-arch/tree/master/core/src/main/java/org/mifos/core/models)** are responsible to model the API response into Data Classes.
  - The response is returned as a **Flowable<T>**.
  - To convert response to **Observable**:
    - `Flowable<Model>?.toObservable()`
  - To convert response to **LiveData**:
    - `Flowable<Model>?.toLiveData()`

### App Module

![1](https://user-images.githubusercontent.com/30969403/90332194-aefd7e80-dfd8-11ea-90cf-a967762cedfa.jpg) ![2](https://user-images.githubusercontent.com/30969403/90332206-bd4b9a80-dfd8-11ea-81bb-38301bddaa10.jpg) ![3](https://user-images.githubusercontent.com/30969403/90332221-cb99b680-dfd8-11ea-8f7a-e1e675a67dd8.jpg)

  - **[App Module](https://github.com/openMF/mifos-android-sdk-arch/tree/master/app)**
  - This contains an example app that demonstrates the usage of the SDK
  - It is implemented using the MVVM Architecture.
  - Contains a **ListView** that demonstrates how to consume the APIs and displays the response.

## Phase 2 - Project Development

Upon further discussions with mentors, we decided to implement **[Swagger Codegen](https://github.com/swagger-api/swagger-codegen)** for generation of the SDK. Swagger Codegen allows us to generate a client library from an **[API Specification File](https://gist.github.com/Grandolf49/7101c0dd473b76f18ae3e801b1be4bb4)**. This Spec File is created based on the [Open API Specification](https://swagger.io/specification/). We can customize the generate library to suit our needs. **[Here](https://github.com/Grandolf49/fineract-client)** is the repository for this task.

### Fineract Client Library Generator
  - **[Fineract Client Generator](https://github.com/Grandolf49/fineract-client)**
  - Swagger Codegen is used to generate a **Java** and **Retrofit2** based Fineract client library.
  - We planned to publish it to **Maven** or **Jitpack** after which it can be added as a dependency in the Android Projects of Mifos.
  - **[CircleCI](https://app.circleci.com/pipelines/github/Grandolf49/fineract-client)** Continuous Integration Tool is also implemented which automates the following things:
    - Executes the [client-generator.sh](https://github.com/Grandolf49/fineract-client/blob/master/client-generator.sh) script to generate the client SDK.
    - Builds the generated client library to make sure it does not break.
    - Whenever **Git Tags** are pushed to mark a particular release, CircleCI automatically creates a GitHub Release and publishes the SDK for further use.
    - For reference: **[CircleCI Configuration File](https://github.com/Grandolf49/fineract-client/blob/master/.circleci/config.yml)**

## Phase 3 - Project Development

After successfully testing the implementation of Swagger Codegen in [finerat-client](https://github.com/Grandolf49/fineract-client) repository, I started working on [Apache Fineract](https://github.com/apache/fineract) to implement the feature of generating the client library as a **Gradle** task. This was attempted last year, but the **[PR](https://github.com/apache/fineract/pull/629/files#r366456519)** was not merged.

### Swagger Codegen Integration in Apache Fineract

Swagger Codegen was successfully integrated in Apache Fineract project. **[FINERACT-838](https://issues.apache.org/jira/browse/FINERACT-838)** is the JIRA Issue for this feature. This feature supports [all clients](https://github.com/swagger-api/swagger-codegen#overview) supported by Swagger Codegen. It uses [OpenAPI Specification Version 3.0.3](https://swagger.io/specification/).

**Note:** The client library is generated using the latest source of Apache Fineract project. It may not work as you expected since the version currentlt deployed on **demo.mifos.io** is `1.0.0` and on **demo.fineract.dev** is `1.3.0`. So always make sure to generate the SDK against the respective deployed version of Fineract.

### Swagger Codegen Workflow

![Swagger Codegen Flow](https://user-images.githubusercontent.com/30969403/91954518-876c1d00-ed1f-11ea-9a8c-f1b9855a1d5a.png)

- **Swagger Gradle Plugin** - This provides a Gradle task **resolve** which generates the **OpenAPI Spec File** of Fineract. This file is later used by **Swagger Codegen** to generate the client library.
- **Configuration JSON File** - This file configures the metadata of the generated client. Things like package name, group id, artifact id, artifact description are all configured from this file
- **Mustache Templates** - These templates are used to customize the generated code according to our needs. If we need to customize or hardcode some specific versions, or if we need to customize the generated documentation, we use the Mustache Templates for this.
- **Swagger Codegen** - It takes all the above things as input and generates a Client Library for us
- **Fineract Client Library** - This is the actual client library generated by Swagger Codegen that users can use in their projects. 

### Merged Pull Requests

These are all the Pull Requests merged into the Apache Fineract Project.

- **[PR-1206](https://github.com/apache/fineract/pull/1206)** adds **Swagger Codegen Support** in Apache Fineract project.
- **[PR-1228](https://github.com/apache/fineract/pull/1228)** adds build tasks in TravisCI for building and testing the generated client library.
- **[PR-1270](https://github.com/apache/fineract/pull/1270)** address the issue [FINERACT-1105](https://issues.apache.org/jira/browse/FINERACT-1105). Swagger Plugin now generates a valid spec file.
- **[PR-1271](https://github.com/apache/fineract/pull/1271)** for [FINERACT-1101](https://issues.apache.org/jira/browse/FINERACT-1101). Generated code was not building successfully. Used Mustache Templates to address this.
- **[PR-1272](https://github.com/apache/fineract/pull/1272)** is a backport PR of **PR-1270** for version `1.4.0`
- **[PR-1285](https://github.com/apache/fineract/pull/1285)** is a backport PR of **PR-1271** for version `1.4.0` 
- **[PR-1293](https://github.com/apache/fineract/pull/1293)** for [FINERACT-1133](https://issues.apache.org/jira/browse/FINERACT-1133). Generated code contained incorrect documentation. Used Mustache Templates to address this.
- **[PR-1295](https://github.com/apache/fineract/pull/1295)** is a backport PR of **PR-1293** for version `1.4.0`

### Generate API Client

In root directory of the project:
- Run `./gradlew resolve`
- Run `./gradlew generateSwaggerCode`

The client code will be generated under `build/swagger-code-fineract`

### Build API Client:

- Run `cd build/swagger-code-fineract`
- Run `mvn clean package` or `./gradlew build`

### Customize Generated Code

Swagger Codegen provides several options to customize the generated code. [Here](https://openapi-generator.tech/docs/generators/java/) are the options available for customization.

- Open the [config.json.template](https://github.com/apache/fineract/blob/develop/fineract-provider/config/swagger/config.json.template) file
- Customize options
- Build the project again as mentioned in **Generate API Client Code** section
  
### Customize using Mustache Templates

Swagger Codegen uses Mustache Templates for generating the client library. For additional customizations you can add/edit custom templates inside the `fineract-provider/config/swagger/templates` folder. 

Make sure you are following the supported templates. Otherwise, the generated code will not build correctly.

- [Java Mustache Templates](https://github.com/swagger-api/swagger-codegen/tree/master/modules/swagger-codegen/src/main/resources/Java)
- [Retrofit2 Mustache Templates](https://github.com/swagger-api/swagger-codegen/tree/master/modules/swagger-codegen/src/main/resources/Java/libraries/retrofit2)

If you need to add templates for a specific library, you need to follow the same directory structure as present in the links above.

### Validate OpenAPI Spec File

The `resolve` task in [build.gradle](https://github.com/apache/fineract/blob/develop/fineract-provider/build.gradle#L212) file will generate the **OpenAPI 3.0.3 Spec File** for the project. To make sure Swagger Codegen generates a correct library, it is important for the OpenAPI Spec file to be valid. Use [Swagger OpenAPI Validator](https://validator.swagger.io/) to validate the spec file.

### JIRA Tickets

These are all the JIRA tickets I worked on.
- [x] **[FINERACT-838](https://issues.apache.org/jira/browse/FINERACT-838)** - Swagger generated client libraries
- [ ] **[FINERACT-1100](https://issues.apache.org/jira/browse/FINERACT-1100)** - Swagger CodeGen WARN i.s.c.v.g.java.AbstractJavaCodegen New (reserved word) cannot be used as model name. Renamed to ModelNew
- [x] **[FINERACT-1101](https://issues.apache.org/jira/browse/FINERACT-1101)** - Swagger CodeGen Test Build using Gradle instead of Maven.
- [ ] **[FINERACT-1102](https://issues.apache.org/jira/browse/FINERACT-1102)** - Swagger Codegen Client JAR should be available on a Maven repo
- [x] **[FINERACT-1105](https://issues.apache.org/jira/browse/FINERACT-1105)** - Swagger generates invalid Open API Specification file
- [x] **[FINERACT-1133](https://issues.apache.org/jira/browse/FINERACT-1133)** - Swagger generated library contains incorrect documentation

### Releasing Fineract Client Library

Finally, after testing everything, the fineract client library is now published [here](https://github.com/openMF/fineract-client). Developers can use it in Android, Java or Kotlin projects. Here is an example to use the library.

**Steps:**

1. Obtain an instance of  **FineractApiClient**
2. Create Service
3. Consume API
4. Handle Response

```java
FineractApiClient apiClient = new FineractApiClient();

AuthenticationHttpBasicApi authApi = apiClient.createService(AuthenticationHttpBasicApi.class);

Call<PostAuthenticationResponse> call = authApi.authenticate("mifos", "password");
call.enqueue(new Callback<PostAuthenticationResponse>() {
    @Override
    public void onResponse(Call<PostAuthenticationResponse> call, Response<PostAuthenticationResponse> response) {
        // Handle Response
    }

    @Override
    public void onFailure(Call<PostAuthenticationResponse> call, Throwable t) {
        // Handle Error
    }
});
```

For more instructions on how to use the library, read [README.md](https://github.com/openMF/fineract-client/blob/master/README.md)

## Conclusion

**Google Summer of Code** with **The Mifos Initiative** was the best experience I have had as a student till now. Getting an opportunity to work with highly skilled developers from the community was very overwhelming. I thank my mentors **Ishan Khanna** and **Rajan Maurya** for guiding me throughout the Summer in my project. I also thank **Ed Cable** and the entire community for their active support throughout GSoC '20.

If you want to know more about the project, feel free to contact me here:
- **chinmaykulkarni8@gmail.com**
- **[LinkedIn](https://www.linkedin.com/in/chinmay-kulkarni-149ab7140/)**
- **[Gitter](https://gitter.im/Grandolf49)** - @Grandolf49