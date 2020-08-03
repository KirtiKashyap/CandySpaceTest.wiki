First of all we need to add these dependencies in build.gradle app module file 

 
Dependency
`
  
    //Testing dependency
    //mockito kotlin for mok
    testImplementation "com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0"
    // required if you want to use Mockito for unit tests
    testImplementation "org.mockito:mockito-core:$mockitoVersion"
    // required if you want to use Mockito for Android tests
    androidTestImplementation "org.mockito:mockito-android:$mockitoVersion"
    //For InstantTaskExecutorRule
    // For UI integration test and Test folder
    androidTestImplementation 'androidx.arch.core:core-testing:2.0.0'
    //For test folder
    testImplementation 'androidx.arch.core:core-testing:2.0.0'
    // Activity Test rule for Instrumentation testing
    androidTestImplementation 'androidx.test:rules:1.1.1'
    androidTestImplementation 'androidx.test:runner:1.1.1'


    //MVVM component dependency
    // LiveData & ViewModel
    implementation "android.arch.lifecycle:extensions:$lifecycle_version"
    implementation 'androidx.lifecycle:lifecycle-extensions:2.1.0'

    // Data binding
    kapt "com.android.databinding:compiler:3.1.3"

    // Retrofit
    implementation "com.squareup.retrofit2:retrofit:$retrofit_version"
    implementation "com.squareup.retrofit2:adapter-rxjava2:$retrofit_version"
    implementation "com.squareup.retrofit2:converter-gson:$retrofit_version"

    // Dagger2
    implementation "com.google.dagger:dagger:$dagger2_version"
    kapt "com.google.dagger:dagger-compiler:$dagger2_version"
    compileOnly "org.glassfish:javax.annotation:3.1.1"

    //RxJava2
    implementation "io.reactivex.rxjava2:rxjava:2.2.0"
    implementation "io.reactivex.rxjava2:rxandroid:2.1.0"
    implementation "io.reactivex.rxjava2:rxkotlin:2.3.0"
    implementation 'com.jakewharton.rxbinding2:rxbinding-kotlin:2.1.1'

    //Glide
    implementation 'com.github.bumptech.glide:glide:4.11.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.11.0'`

Create a Project structure
right click on the project structure and create packages

1.base
2.injection
3.model
4.network
5.utils
6.view
7.viewmodel

In the base folder create an abstract BaseViewModel class

`
abstract class BaseViewModel : ViewModel() {

    private var mApplication: Application? = null

    /**
     * Return the application.
     */
    open fun <T : Application?> getApplication(): T {
        return mApplication as T
    }
    private val injector: ViewModelInjector = DaggerViewModelInjector
        .builder()
        .networkModule(NetworkModule)
        .build()

    init {
        inject()
    }

    /**
     * Injects the required dependencies
     */
    private fun inject() {
        when (this) {
            is UserListViewModel -> injector.inject(this)
        }
    }
}
`  


