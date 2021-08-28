**Generator Script**

```
MaxRate=:MaxBatteryPower
:GeneratorUnitLimit=:MinEPS+(MaxRate-:StoredBatteryPower)/85 goto2

// :MinEPS = Hybrid button with name "MinESP"
// :MinEPS values On = 65
// This allows you to have a pre-charged power when using Lasers
```

> ### Let's break down the script.

With `MaxRate=:MaxBatteryPower`, we are fetching the global value of `:MaxBatteryPower`. That\`s normally about `10000`.
Now `MaxRate` will have the value of `10000`, so calculate `MaxRate-:StoredBatteryPower`.

Let\`s say it\`s `10000-4000`, that will give the value of `6000` and `6000/85` will translate to about `70%` generator power.
Of course this will be calculated without thinking about `:MinEPS`,

As you probably understood by now. YOLOL contains alot of math.