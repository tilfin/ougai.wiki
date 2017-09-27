- Use `gem 'logglier'` [freeformz/logglier](https://github.com/freeformz/logglier)
- Use `Logglier::Client` directly, not `Logglier`, specified Client contructor arguments are the same.

## An example

1. Browse https://<your domain>.loggly.com/sources/setup/ruby-app-setup
2. Find new endpoint URL the 1st argument of `Logglier.new` in the last section of Step 1
3. Set the URL to LOGGLY_URL in the following code

```ruby
require 'rubygems'
require 'ougai'
require 'logglier'

LOGGLY_URL = "https://logs-01.loggly.com/inputs/[TOKEN]/tag/ruby/"

logger = Ougai::Logger.new(STDOUT)

loggly_client = Logglier::Client.new(LOGGLY_URL, threaded: true)
logger.extend Ougai::Logger.broadcast(Ougai::Logger.new(loggly_client))

logger.debug('Debugging', data_id: 1, data_flag: true)

begin
  raise StandardError, 'fatal error'
rescue => ex
  logger.fatal('Unexpected!', ex)
end

logger.info({
  msg: 'Request', method: 'GET', path: '/login',
  format: 'html', controller: 'LoginController',
  action: 'new', status: 200
})
```

A Logger outputs to STDOUT with forwarding to Loggly.

## Result on Loggly Web Console

![LogglyWebResult](https://raw.githubusercontent.com/wiki/tilfin/ougai/images/ougai_loggly.png)
