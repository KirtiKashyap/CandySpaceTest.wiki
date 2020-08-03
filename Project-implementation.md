Create a Project structure
right click on the project structure and create packages

1.base
2.injection
3.model
4.network
5.utils
6.view
7.viewmodel

Lifecycle library
We want the BaseViewModel to extend the ViewModel class of Android Architecture Components. So we will add a dependency to the lifecycle extension library (which includes both ViewModel and LiveData libraries) in our project.
In the project’s build.gradle file, add a line to define the version of the lifecycle extension library:
`
buildscript {
    ext.kotlin_version = '1.2.30'
    ext.lifecycle_version = '1.1.1'
    
    //...
}
`
Then in the module’s build.gradle file, add the dependency to the lifecycle extension library:
`//...
dependencies {
    //...

    // LiveData & ViewModel
    implementation "android.arch.lifecycle:extensions:$lifecycle_version"
}`

After syncing the project with gradle files, you will be able to add the BaseViewModel class.

****BaseViewModel
Add a kotlin class named BaseViewModel in the base package we just created. As we will use it for dependency injection only, we will leave it empty for now:
`import android.arch.lifecycle.ViewModel

abstract class BaseViewModel: ViewModel(){
    //...
}`

****Model
Now that we have created the base ViewModel, let us focus on the model. 
All is just about defining User object as it is in the Stack Exchange API. Just go to the below link.
https://api.stackexchange.com/docs/users

Copy response of Api go to AndroidStududio IDE right click on model package new select Kotlin Data class file from JSON give your class name and select JSON option in Advance tab. Then your model data class will auto generate.
****Retrofit
Now that model is done, we will have to retrieve a list of User from the StockExchange API. Because we will use Retrofit to do so, we will add a dependency to that library. First, edit the project’s build.gradle file in order to add the version number of the Retrofit library:
`buildscript {
    ext.kotlin_version = '1.2.30'
    ext.lifecycle_version = '1.1.1'
    ext.retrofit_version = '2.4.0'

    //...
}`
We will also add Retrofit’s adapters and converters as we will use RxJava to subscribe to the API calls and Gson to parse the JSON files. Just add the following lines to the module’s build.gradle file:

`//...
dependencies {
    // ...
 implementation "com.squareup.retrofit2:retrofit:$retrofit_version"
    implementation "com.squareup.retrofit2:adapter-rxjava2:$retrofit_version"
    implementation "com.squareup.retrofit2:converter-gson:$retrofit_version"
}`

Let us create now a package named network in which we will place the interface RemoteApi in charge of retrieving posts:

`/**
 * The interface which provides methods to get result of webservices
 */
interface RemoteApi {
    /**
     * Get the list of the users from the API
     */
    @GET("users")
    fun getData(
        @Query("order") order: String,
        @Query("sort") sort: String,
        @Query("site") site: String
    ): Observable<UserData>
}`
We will take the opportunity to create a Kotlin file named ApiConstants.kt in a package named utils to define some constants.
`class ApiConstants {

    companion object {
        /** The base URL of the API */
        val BASE_URL = "https://api.stackexchange.com/2.2/"

        /** Query @param */
        const val SITE = "stackoverflow"
        const val SORT = "reputation"
        const val ORDER = "desc"

    }
}`

That’s it. We will instantiate Retrofit in the next part about Dagger 2.
****Dagger 2
Now, let us take advantage of dependency injection to let Retrofit services be injected in the ViewModel. First, let us add the version number of the Dagger library in the project’s build.gradle file:
`buildscript {
    ext.kotlin_version = '1.2.30'
    ext.lifecycle_version = '1.1.1'
    ext.retrofit_version = '2.4.0'
    ext.dagger2_version = '2.16'

    //...
}`

We will start by adding Dagger 2 libary dependency in the build.gradle file of the module. As Dagger 2 includes an annotation processor, we will also have to apply kotlin-apt plugin to the module:
`apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-android-extensions'
apply plugin: 'kotlin-kapt'

// ...

dependencies {
    // ...

    // Dagger 2
    implementation "com.google.dagger:dagger:$dagger2_version"
    kapt "com.google.dagger:dagger-compiler:$dagger2_version"
    compileOnly "org.glassfish:javax.annotation:3.1.1"
}`

****Injecting Retrofit
We will have to create a module to inject the Retrofit instance in the ViewModel. We will name this module NetworkModule and will place it in a package namedmodule which is placed in a package named injection which has to be added to the root package of your application.
We will also make the module and provider methods Singleton as we do not want to instantiates those each time we use it:

`
/**
 * Module which provides all required dependencies about network
 */
@Module
// Safe here as we are dealing with a Dagger 2 module
@Suppress("unused")
object NetworkModule {

    /**
     * Provides the service implementation.
     * @param retrofit the Retrofit object used to instantiate the service
     * @return the Post service implementation.
     */
    @Provides
    @Reusable
    @JvmStatic
    internal fun provideUserListApi(retrofit: Retrofit): RemoteApi {
        return retrofit.create(RemoteApi::class.java)
    }

    /**
     * Provides the Retrofit object.
     * @return the Retrofit object
     */
    @Provides
    @Reusable
    @JvmStatic
    internal fun provideRetrofitInterface(): Retrofit {
        return Retrofit.Builder()
            .baseUrl(ApiConstants.BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .addCallAdapterFactory(RxJava2CallAdapterFactory.createWithScheduler(Schedulers.io()))
            .build()
    }
}`

Now that the modules are developed we can go further to the development of the application itself.
We will add a package viewmodel to the root package of the application, and in order to add Views and ViewModels related to posts in it.
****ViewModel component and injection
Let us create a UserListViewModel class which will be our ViewModel. For now, we will only get results from API then display it in the view.
First thing we will need so is an instance of RemoteApi class in order to get the result from API. This instance will be injected by Dagger:
`class UserListViewModel:BaseViewModel(){
    @Inject
    lateinit var postApi: RemoteApi
}`
Then, we will create a component package in injection package and create a ViewModelInjector in it:
`/**
 * Component providing inject() methods for presenters.
 */
@Singleton
@Component(modules = [(NetworkModule::class)])
interface ViewModelInjector {

    /**
     * Injects required dependencies into the specified UserListViewModel.
     * @param userListViewModel UserListViewModel in which to inject the dependencies
     */
    fun inject(userListViewModel: UserListViewModel)

    @Component.Builder
    interface Builder {
        fun build(): ViewModelInjector

        fun networkModule(networkModule: NetworkModule): Builder
    }
}`
All we have to do now is to inject required dependencies in BaseViewModel class:
`abstract class BaseViewModel : ViewModel() {
    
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
}`

****Retrieve data in ViewModel
Now that injection of RemoteApi injection has been done, let’s retrieve the data from the API. We will need to perform the call in background thread while we want to perform actions with the result on Android main thread. To do so, we will use RxAndroid library. In order to add dependency to that library in our project, just add the following lines to the build.gradle file of the module:

`dependencies {
    //...
//RxJava2
    implementation "io.reactivex.rxjava2:rxjava:2.2.0"
    implementation "io.reactivex.rxjava2:rxandroid:2.1.0"
    implementation "io.reactivex.rxjava2:rxkotlin:2.3.0"
    implementation 'com.jakewharton.rxbinding2:rxbinding-kotlin:2.1.1'}`

 Then, go back to the UserListViewModel class as it is now time to write the method to get the results:
`
class UserListViewModel:BaseViewModel(){
    @Inject
    lateinit var postApi: RemoteApi

    private lateinit var subscription: Disposable

    init{
        loadPosts()
    }

    private fun loadPosts(){
        subscription = postApi.getPosts( /** Query @param */
            ApiConstants.ORDER,
            ApiConstants.SORT,
            ApiConstants.SITE)
                .subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread())
                .doOnSubscribe { onRetrievePostListStart() }
                .doOnTerminate { onRetrievePostListFinish() }
                .subscribe(
                        { onRetrievePostListSuccess() },
                        { onRetrievePostListError() }
                )
    }

    private fun onRetrievePostListStart(){

    }

    private fun onRetrievePostListFinish(){

    }

    private fun onRetrievePostListSuccess(){

    }

    private fun onRetrievePostListError(){

    }
}

`
ViewModel onCleared()
Now, we would like to be able to dispose subscription property when the ViewModel is no longer used and will be destroyed. Android ViewModel provides the onCleared() method which will be called when this occurs:
`class UserListViewModel:BaseViewModel(){
    // ...

    private lateinit var subscription: Disposable
  
    // ...

    override fun onCleared() {
        super.onCleared()
        subscription.dispose()
    }

    // ...
}`

****LiveData
Now, we will add a MutableLiveData the view will be able to observe in order to update the visibility of the ProgressBar we will show while retrieving the data from the API.
`class UserListViewModel:BaseViewModel(){
    // ...

    val loadingVisibility: MutableLiveData<Int> = MutableLiveData()

    // ...

    private fun onRetrievePostListStart(){
        loadingVisibility.value = View.VISIBLE
    }

    private fun onRetrievePostListFinish(){
        loadingVisibility.value = View.GONE
    }

    private fun onRetrievePostListSuccess(){

    }

    private fun onRetrievePostListError(){

    }
}`
****Layout, DataBinding and BindingAdapters
For this part, we will use DataBinding and DataBinders, so we will need to use those libraries in our project. We will also add a ConstraintLayout and RecyclerView for the layout. To add them, let us first specify the version number of the android support library in the project build.gradle file:
Now we can edit the build.gradle file of the module:
All dependency which I include in my build.gradle file 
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




