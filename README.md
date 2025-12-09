# Client REST Android Retrofit (XML & JSON)

A simple Android application that demonstrates REST API integration using Retrofit with support for both XML and JSON data formats.

## Features

- REST API client using Retrofit
- Support for JSON format (Gson converter)
- Support for XML format (SimpleXML converter)
- Account management (Compte)
- Modern Android development with Kotlin and Java

## Technologies Used

- **Retrofit 2.9.0** - HTTP client for Android
- **Gson Converter** - JSON serialization/deserialization
- **SimpleXML Converter** - XML serialization/deserialization
- **Android SDK** (Min SDK: 24, Target SDK: 36)

## Project Structure

```
app/src/main/java/ma/projet/
├── MainActivity.java
├── adapter/
│   └── CompteAdapter.java
├── api/
│   └── CompteService.java
├── config/
│   └── RetrofitClient.java
├── entities/
│   ├── Compte.java
│   └── CompteList.java
└── repository/
    └── CompteRepository.java
```

## Dependencies

Add these dependencies to your `app/build.gradle.kts`:

```kotlin
implementation "com.squareup.retrofit2:retrofit:2.9.0"
implementation "com.squareup.retrofit2:converter-gson:2.9.0"
implementation "org.simpleframework:simple-xml:2.7.1"
implementation "com.squareup.retrofit2:converter-simplexml:2.9.0"
implementation "com.squareup.retrofit2:converter-jaxb:2.9.0"
```

