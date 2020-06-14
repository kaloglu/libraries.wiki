Create an base fragment as a application specific
 
```kotlin
abstract class ATBaseFragment<VDB, VM>(resourceLayoutId: Int) : BindingFragment<VDB, VM>(resourceLayoutId)
        where  VDB : ViewDataBinding, VM : BindableViewModel<*, *> {

    override val activity by lazy { getActivity() as ATBaseActivity }
    override val application by lazy { activity.application }

    internal val navController by lazy { activity.navController }

    val loginViewModel: LoginViewModel by activityViewModels { LoginViewModelFactory(lifecycle) }

    override fun getBindingVariable() = BR.viewModel

    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if (requestCode == TwitterAuthConfig.DEFAULT_AUTH_REQUEST_CODE)
            twitterLogin?.onActivityResult(requestCode, resultCode, data)
    }

}
```