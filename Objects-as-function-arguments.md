TradeStation does not allow objects and objects properties as arguments for functions.

This is an example.

Let's have a function `c2api_SendSignal` with this declaration:

![Function definition](https://github.com/Svancara/C2TradeStationApi/raw/master/images/c2api_SendSignal_Definition_for_params_problem_demo.png)


When we try to use this function using Order object properties as arguments, we get a compilation error

**`method arguments cannot be used as inputs due to their life time`**

This is it:

![Compilation](https://github.com/Svancara/C2TradeStationApi/raw/master/images/c2api_SendSignal_usage_for_params_problem_demo.png)

So it looks like we need to store all objects properties to local variables at first and use those local variables as arguments for a function call.

It is a little more verbose usage than one would expected, but this way we can have a common EasyLanguage functions for Collective2 API implementation.
