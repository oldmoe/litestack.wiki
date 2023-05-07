# The Litemetric guide
Litemetric, a part of Litestack, is a low overhead, simple and generic telemetry tool that collects runtime data about Ruby and Rails applications.

Litemetric, as other components in Litestack is built on top of SQLite. It uses the embedded database engine to store and query telemetry data. As a result, Litemetric is a very low maintenance system. There is no need to setup/maintain/monitor any service aside from the application that integrates Litemetric. 

Litemetric follows a simplistic approach where it tries to Nprovide easy enough APIs to cover most of the needed cases for event acquisition and measurement. It does not attempt to be an elaborate performance monitoring system. Still, it can be sufficient for many application needs, zero administrative overhead is a plus!.

Litestack components (e.g. Litejob, Litecache, Litecable) can optionally use Litemetric to report on usage and performance.

## Features & Roadmap
 - [x] Capture single/multishot events
 - [x] Measure single/multishot events 
 - [x] Snapshot information capturing 
 - [x] In memory aggregation
 - [x] Background aggregator
 - [x] Background garabage collector
 - [x] Thread safety
 - [x] Async/Fiber Scheduler integration
 - [x] Graceful shutdown
 - [x] Fork resilience 
 - [ ] Polyphony integration 
 - [ ] Web reporting interface 

## How to use Litemetric?
For any class for which you need to collect metrics just include the Litemetric::Measurable module. Then we can set a unique identifier for the class by overriding the #metrics_identifier method. 

Capturing and measuring events can then happen whenever required in the object methods.
```ruby
# note that we only need to require litestack
# you could still do require 'litestack/litemetric'
class ImportantClass
  include Litemetric::Measurable

  # override the default identifier
  def metrics_identifier
    self.class.name
  end

  # the captured action will only be counted
  # the database will have a count of times the event was captured
  def simple
    # do something
    capture("simple")
  end

  # the measured action will also capture the runtime of the action
  # the database will have a count of times the event was measured and the total time measured
  def complex
    measure("complex") do
      # do something
    end
  end
```
Events can optionally have keys, to be able to differentiate them, here is an example that uses both event and key names when reporting a metrics:

```ruby
class Ticker
  def change(symbol, value)
    capture("change", symbol, value)
  end
end
```
This will results in each symbol being unique in the metrics database, such that it can be reported on alone or in aggregation with other symbols under the same "change" action.

Sometimes an action needs to be report on multiple keys at the same time. Like for example when you need to report job insertion rate for each named queue and for all the queues at once. Litemetric provides a simple way to achieve this

```ruby    
  # capture multiple events in one shot
  def enqueue(queue_name, job)
    # do the action
    capture("enqueue", ["all", queue_name])
  end

  # also with measurement
  def perform(queue_name, job)
    measure(perform, ["all", queue_name]) do
      # do the action
    end
  end  
```
The above results in two entries being captured/measured, one for the specific queue and one that aggregates over all queues. 

#### Configuring Litemetric
Litemetric looks for a litemetric.yml file in its working directory, the syntax and defaults for the file are as follows:
```yaml
path: '/queue.db' # where the database file resides
queues:
  - [default, 1] # default queue with the lowest priority 
  - [urgent, 10, spawn] # this is not a default, a higher priority queue which will run every job in its own thread or fiber 
workers: 5 # how many threads/fibers to spawn for queue processing
retries: 5 # how many times to retry a failed job before giving up
retry_delay: 60 # seconds
retry_delay_multiplier: 10 # 60 -> 600 -> 6000 and so on 
dead_job_retention: 864000 # 10 days to keep completely faild jobs in the _dead queue
gc_sleep_interval: 7200 # 2 hours of sleep between checking for dead jobs that are ready to be buried forever
logger: STDOUT # possible values are STDOUT, STDERR, NULL or a file location
```

> The db path should preferably be outside of your application folder, in order to prevent accidental overrides during deployment

### Enabling metric collection for Litejob & Litecache 
You can simply use the native interface in your Rails application, but if you want to specifically use the ActiveJob interface you can configure it as such in your environment file (e.g. production.rb)
```yaml
 metrics: true # default is false
```

## Viewing metrics

TODO

