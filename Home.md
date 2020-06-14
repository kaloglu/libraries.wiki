I tried to avoiding boilerplate codes. I hope to it helps for quick and simple implemantation with less code. 
If you find any issues let me know. 

**ktx:1.1.0** = That library very beginner level and it has some useful extensions. 
```gradle
    implementation 'com.github.kaloglu.libraries:ktx:latestVersion'
```
**ui:1.1.0** = Targeted avoiding boilerplate codes with basic BaseFragment and BaseRecyclerAdapter. It has simple implementation rules. 
```gradle
    implementation 'com.github.kaloglu.libraries:ktx:latestVersion' //required
    implementation 'com.github.kaloglu.libraries:ui:latestVersion'
```

**viewmodel:1.1.0** = (**Experimental**) Targeted to serve solution with consolidate Mvvm and Mvi patterns solutions for stateful viewmodel on these which are abstract class as ViewModelFragment, BaseViewModel, etc...  
```gradle
    implementation 'com.github.kaloglu.libraries:ktx:latestVersion' //required
    implementation 'com.github.kaloglu.libraries:ui:latestVersion' //required
    implementation 'com.github.kaloglu.libraries:viewmodel:latestVersion'
```
**databinding4vm:1.1.0** = (**Experimental**) Targeted to serve DataBinding solutions with quick coding and simple implement on these which are [BindingFragment](https://github.com/kaloglu/libraries/wiki/BindingFragment), [BindableViewModel](https://github.com/kaloglu/libraries/wiki/BindableViewModel) and [DataBoundRecyclerAdapter](https://github.com/kaloglu/libraries/wiki/DataBoundRecyclerAdapter) as abstract classes.
```gradle
    implementation 'com.github.kaloglu.libraries:ktx:latestVersion' //required
    implementation 'com.github.kaloglu.libraries:ui:latestVersion' //required
    implementation 'com.github.kaloglu.libraries:viewmodel:latestVersion' //required
    implementation 'com.github.kaloglu.libraries:databinding4vm:latestVersion'
```

**Sample implementations for DataBinding4VM**
* [BindingFragment](https://github.com/kaloglu/libraries/wiki/BindingFragment)
* [BindableViewModel](https://github.com/kaloglu/libraries/wiki/BindableViewModel)
* [DataBoundRecyclerAdapter](https://github.com/kaloglu/libraries/wiki/DataBoundRecyclerAdapter)
* [Interractors](https://github.com/kaloglu/libraries/wiki/Interractors)
* [States & Events for MVI](https://github.com/kaloglu/libraries/wiki/States-&-Events-for-MVI)
