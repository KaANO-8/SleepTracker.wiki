```kotlin
private const val BASE_URL = "https://yllyhjx922.execute-api.us-east-1.amazonaws.com"

private val interceptor = HttpLoggingInterceptor().apply {
    setLevel(HttpLoggingInterceptor.Level.BODY)
}

private val client = OkHttpClient.Builder().addInterceptor(interceptor).build()

// Setting up retrofit builder
private val retrofitBuilder = Retrofit.Builder()
    .client(client)
    .addConverterFactory(GsonConverterFactory.create())
    .addCallAdapterFactory(CoroutineCallAdapterFactory())
    .baseUrl(BASE_URL)
    .build()
```