- Use `gem 'le'` [Logging to Logentries in Ruby](https://github.com/rapid7/le_ruby)
- Use `Le::Host` directly, not `Le`

## An example

```ruby
require 'rubygems'
require 'ougai'
require 'le'

LOGENTRIES_TOKEN = 'xxxx-xxxx-xxxx-xxxx-xxxxxxx'

host = Le::Host.new(LOGENTRIES_TOKEN, false, false, true, ['', 10000], '', [false, ''], nil, false)

logger = Ougai::Logger.new(host)
logger.formatter.with_newline = false
logger.debug('Debug!', custom_data: { id: 1, name: 'something' })

begin
  1 / 0
rescue => e
  logger.error('error occurred', e)
end

#logger.close # relying on at_exit handler for shutdown, do not close
```

## Result on Logentries Web Console

![LogentriesWebResult](https://raw.githubusercontent.com/wiki/tilfin/ougai/images/ougai_logentries.png)