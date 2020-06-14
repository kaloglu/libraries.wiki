
**Sample for Implementation fragment scoped States & Events implementation for MVI via sealed class**
```kotlin
sealed class LoginState : State {
    object UnAuthenticated : LoginState(), State.Success
    data class Authenticated(val user: User) : LoginState(), State.Success
}

sealed class LoginEvent : Event {
    data class LogIn(val user: User) : LoginEvent(), Event.Custom
    data class LoggedIn(val user: User) : LoginEvent(), Event.Custom
    object LogOut : LoginEvent(), Event.Custom
    object LoggedOut : LoginEvent(), Event.Custom
}

sealed class TweetListState : State {
    object Empty : TweetListState(), State.Empty
    object Success : TweetListState(), State.Success
    data class Error(val message: String) : TweetListState(), State.Error {
        override val error: ErrorModel
            get() = ErrorModel(message = message)
    }

    object Loading : TweetListState(), State.Loading

}

sealed class TweetListEvent : Event {
    data class GetTweetList(val userId: Long) : TweetListEvent(), Event.Custom
    data class ShowError(val message: String) : TweetListEvent(), Event.Custom
    data class ShowLoading(val data: List<Tweet>?) : TweetListEvent(), Event.Custom
}

```

**Sample for Implementation BindableViewModel with MVI Events & States**
```kotlin
@ExperimentalCoroutinesApi
@InternalCoroutinesApi
class TweetListViewModel(private val getTweetListUseCase: GetTweetListUseCase)
    : BindableViewModel<TweetListEvent, TweetListState>(TweetApplication.instance) {

    @get:Bindable
    var list by bindable(listOf<TweetWithUser>())
        internal set

    init {
        onInit()
    }

    override fun onInit() {
        getTweetListUseCase.coroutineScope = viewModelScope
        getTweetListUseCase.onEach {
            it.handleResource()
        }
    }

    override fun onEvent(event: TweetListEvent) {
        super.onEvent(event)
        when (event) {
            is TweetListEvent.GetTweetList -> getTweetListUseCase.execute(event.userId)
        }
    }

    /**
    * Handling for Network states
    **/
    @Suppress("UNCHECKED_CAST")
    private fun <T> Resource<T>.handleResource() =
            when (status) {
                Status.ERROR -> postState(TweetListState.Error(message!!))
                Status.LOADING -> postState(TweetListState.Loading)
                Status.SUCCESS -> setList(data!! as List<TweetWithUser>, TweetListState.Success)
                Status.EMPTY -> setList(listOf(), TweetListState.Empty)
            }

    @ExperimentalCoroutinesApi
    @InternalCoroutinesApi
    fun setList(list: List<TweetWithUser>, state: TweetListState? = null) {
        this.list = list.toMutableList()
        state?.let {
            postState(state)
        }
    }
}
```

**Sample for Implementation BaseViewModelFactory**
```kotlin
@InternalCoroutinesApi
@ExperimentalCoroutinesApi
class TweetListViewModelFactory constructor(lifecycle: Lifecycle, private val getUseCase: GetTweetListUseCase = GetTweetListUseCase())
    : BaseViewModelFactory<AndroTweetApp>(AndroTweetApp.instance, lifecycle) {

    @Suppress("UNCHECKED_CAST")
    override fun <VM : ViewModel?> create(modelClass: Class<VM>) = when {
        TweetListViewModel::class.java.isAssignableFrom(modelClass) -> {
            registerLifecycle(lifecycle)
            TweetListViewModel(getUseCase) as VM
        }
        else -> super.create(modelClass)
    }

    private fun registerLifecycle(lifecycle: Lifecycle) {
        getUseCase.registerLifecycle(lifecycle)
    }
}
```
**Sample fro Implementation UseCase**
```kotlin
@ExperimentalCoroutinesApi
@InternalCoroutinesApi
class GetTweetList(
        private val repository: TweetListRepository = TweetListRepository.getInstance()
)
    : UseCase<List<TweetWithUser>, TimelineResult<SdkTweet>, GetTweetList.Request>() {

    override var request: Request = Request()

    override fun registerLifecycle(lifecycle: Lifecycle) {
        super.registerLifecycle(lifecycle)
        repository.registerLifecycle(lifecycle)
    }

    override suspend fun saveCallResult(result: TimelineResult<SdkTweet>) = 
        repository.insertAll(result.items.mapToRoomModel())

    override fun createCall() = fetchData<TimelineResult<SdkTweet>>(request.userId, request.count)

    override fun shouldFetch(data: List<TweetWithUser>) = data.isEmpty() || data.first().tweet.cachedAt.isToday().not()

    override fun loadFromDb() = repository.get(request.userId, request.count) // Flowable

    fun execute(userId: Long) {
        request.userId = userId
        return execute()
    }

    fun onEach(action: suspend (Resource<List<TweetWithUser>>) -> Unit) =
            this.flow.onEach(action).launchIn(coroutineScope)

    @Throws(TwitterException::class)
    fun <R : TimelineResult<SdkTweet>> fetchData(userId: Long?, count: Int = 20): Flow<R> {
        val fetch: MutableLiveData<R> = MutableLiveData()

        //region Twitter SDK implementation
        val userTimeline = UserTimeline.Builder()
                .userId(userId)
                .includeReplies(false)
                .includeRetweets(false)
                .maxItemsPerRequest(count)
                .build()

        userTimeline.next(null, object : Callback<TimelineResult<SdkTweet>>() {
            @Suppress("UNCHECKED_CAST")
            override fun success(result: Result<TimelineResult<SdkTweet>>) {
                fetch.postValue(result.data as R)
            }

            override fun failure(exception: TwitterException) {
                Log.e("userTimeline services", exception.localizedMessage ?: "HATA")
                exception.printStackTrace()
                throw exception
            }

        })
        //endregion
        return fetch.asFlow()
    }

    data class Request(var count: Int = 10) : UseCase.Request {
        var userId by Delegates.notNull<Long>()
    }

}
```

**Sample for Implementation DataBoundRecyclerAdapter**
```kotlin
class TimelineAdapter : DataBoundRecyclerAdapter<TweetWithUser>() {

    override fun setBindVariable(viewDataBinding: ViewDataBinding, recylerItem: TweetWithUser) {
        viewDataBinding.setVariable(BR.tweetWithUser, recylerItem)
    }
}
```

**Simple Databinding xml for RecyclerView usage**
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:binding="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

    <data>

        <variable
            name="adapter"
            type="com.zsk.androtweet.adapters.TimelineAdapter" />

        <variable
            name="viewModel"
            type="com.zsk.androtweet.viewmodels.TweetListViewModel" />

    </data>

    <androidx.constraintlayout.widget.ConstraintLayout
        android:id="@+id/rootLayout"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".ui.fragments.TweetListFragment">

        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/tweetsRecyclerView"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            binding:adapter="@{adapter}"
            binding:items="@{viewModel.list}"
            binding:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"
            tools:itemCount="10"
            tools:listitem="@layout/tweets_layout" />

    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```

**Sample for tweets_layout**
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">

    <data>

        <variable
            name="tweetWithUser"
            type="com.zsk.androtweet.models.TweetWithUser" />

    </data>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:clickable="false"
        android:gravity="center"
        android:orientation="horizontal">

        <LinearLayout
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical">

            <TextView
                android:id="@+id/time_on_tweets"
                android:layout_width="wrap_content"
                android:layout_height="0dp"
                android:layout_gravity="end"
                android:layout_marginEnd="5.0dip"
                android:layout_weight="1.0"
                android:gravity="end"
                android:text="@{tweetWithUser.tweet.createdAt}"
                android:textAppearance="?android:textAppearanceSmall"
                android:textSize="12.0sp"
                android:textStyle="bold|italic" />

            <LinearLayout
                android:layout_width="fill_parent"
                android:layout_height="68.0dip"
                android:orientation="horizontal">

                <TextView
                    android:id="@+id/tweet_on_tweets"
                    android:layout_width="240.0dip"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="2.0dip"
                    android:layout_marginEnd="5.0dip"
                    android:clickable="false"
                    android:linksClickable="false"
                    android:longClickable="false"
                    android:text="@{tweetWithUser.tweet.text}"
                    android:textSize="12sp" />

                <LinearLayout
                    android:layout_width="wrap_content"
                    android:layout_height="fill_parent"
                    android:gravity="center|top"
                    android:orientation="vertical">

                    <ImageView
                        android:id="@+id/rt_img"
                        android:layout_width="40.0dip"
                        android:layout_height="40.0dip"
                        android:padding="7.0dip"
                        android:src="@drawable/no_retweet" />

                    <TextView
                        android:id="@+id/rtCount_on_tweets"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:gravity="start"
                        android:text="@{Integer.toString(tweetWithUser.tweet.favoriteCount)}"
                        android:textSize="9.0sp"
                        android:textStyle="bold" />
                </LinearLayout>

                <LinearLayout
                    android:layout_width="wrap_content"
                    android:layout_height="fill_parent"
                    android:gravity="center|top"
                    android:orientation="vertical">

                    <ImageView
                        android:id="@+id/fav_img"
                        android:layout_width="40.0dip"
                        android:layout_height="40.0dip"
                        android:padding="7.0dip"
                        android:src="@drawable/no_favorites" />

                    <TextView
                        android:id="@+id/favCount_on_tweets"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:gravity="start"
                        android:text="@{Integer.toString(tweetWithUser.tweet.retweetCount)}"
                        android:textSize="9.0sp"
                        android:textStyle="bold" />
                </LinearLayout>
            </LinearLayout>
        </LinearLayout>
    </LinearLayout>
</layout>
```