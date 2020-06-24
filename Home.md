##### Library purposed for reactive streams based databinding. 

***

### Smart

Imagine next: 
1. `View` from Android SDK can get `Flowable` from RxJava or `Flow` from kotlin-coroutines as function parameter and when reactive stream emits new value `View` changes its state on screen. 
2. `View` knows when it must subscribe on data stream or, more importantly, when it must unsubscribe from data stream. 
3. `View` can emits values into reactive stream (text changes, scroll position or any).

This library implements just that.

Functions, that gets data stream abstraction as parameter wrote as extension (thanks for kotlin) for `View`. Subscriptions managing happens under the hood. There are most used functions for different `View`s exposed in library to gets reactive stream as parameter. 

_For example:_

Reactive set alpha on `View`:

``` kotlin
fun View.setAlpha(alpha: Flowable<Float>)
```

Reactive set text on `TextView`:

``` kotlin
fun <T : CharSequence> TextView.setText(text: Flowable<T>)
```

Reactive set progress on `ProgressBar`:

``` kotlin
fun ProgressBar.setProgress(progress: Flowable<Int>)
```

***

### Configurable


I have not exposed all possible functions on View into fun with reactive stream parameter yet, but you can easy do it yourself with function `addSetter` from library:

``` kotlin
fun <V : View> V.addSetter(dataflow : FLOWABLE_TYPE<DATA>, dataSetterCallback : V.(DATA) -> Unit)
```

**V** - any `View`, also used as receiver in `dataSetterCallback` param

**FLOWABLE_TYPE** - `Flowable` from RxJava2 and `Flow` from kotlin-coroutines for now, but there are plans to add any ports: For RxJava3(1), LiveData. `View` handle subscription on this data stream under the hood

**DATA** - data type, also comes in `dataSetterCallback` param 

All it means that on any `View` (even on custom) you can make facade extension function, with "speaking" name and that hides `addSetter` call

_For example:_
``` kotlin
fun ImageView.setImageUrl(image : Flowable<String>) =
    addSetter(image) { url ->
        Glide.with(this)
            .load(url)
            .diskCacheStrategy(DiskCacheStrategy.ALL)
            .into(this)
    }
```

_Or_

``` kotlin
fun RadioButtonImageView.setSelected(selected: Flowable<Boolean>) =
    addSetter(selected) { selected -> isChecked = selected }
``` 

_Library functions use exactly the same way:_
``` kotlin
fun View.setAlpha(alpha: Flowable<Float>) =
    addSetter(alpha) { a ->
        this.alpha = when (a) {
            in 0.0..1.0 -> it
            else -> throw IllegalArgumentException("Alpha must be in 0..1f range, current value is $a")
        }
    }
```

Cool, innit?

But **even more!** You can create custom `addSetter` to any purpose, if you dive deeper :) More about it described in '2. Core' section. **_(Not decribed yet, but coming soon)_**

***
### Details

This library made for DSL based layouts (anko, splitties), but it lay on extension functions for Android View. This leads that you can use it with any kind of `View` and any kind of `View`s providing type, even with `View` initalized by `findViewById` function. 

There are no extra dependencies used, only stream libraries and `androidx` views different for each artifact of library.

Details will be described on next pages, important parts are
* [UsageExamples](https://github.com/iamthevoid/android-dsl-databinding/wiki/1.-Usage-Examples)
* [Core (How it works)](https://github.com/iamthevoid/android-dsl-databinding/wiki/2.-Core)
* [Two Way databinding (View as emitter)](https://github.com/iamthevoid/android-dsl-databinding/wiki/3.-Two-Way-Databinding)
* [AdapterViews (RecyclerView, ViewPager)](https://github.com/iamthevoid/android-dsl-databinding/wiki/4.-AdapterViews-(RecyclerView,-ViewPager))
* [Pagination Loader](https://github.com/iamthevoid/android-dsl-databinding/wiki/5.-Pagination-loader)
* [Espresso Testing ](https://github.com/iamthevoid/android-dsl-databinding/wiki/6.-Espresso-testing)
* [Adding to project](https://github.com/iamthevoid/android-dsl-databinding/wiki/7.-Adding-to-project)