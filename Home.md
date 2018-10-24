# IntervalGenerator
This class should return an interval instance which can be used to manage a single interval session.

## methods
- generate(config)
- startOrPause()
- stop()

## config
- category

## enum
```
IntervalType {
  case work = 25 mints
  case short = 5 mints
  case long = 15 mints
}
```

# LoopGenerator
This class will manage a single loop which includes a full set of work, short and long intervals.

## methods 
- generate(config)
- startOrPause()
- stop()
- reset()