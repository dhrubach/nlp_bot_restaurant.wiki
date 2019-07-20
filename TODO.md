## Actions
  1. ~~send email~~
  2. ~~custom action - restart~~
  3. ~~handle budget inside restaurant search~~
  4. override action_default_fallback

## Stories

### Completed
  1. location - cuisine - budget - email - valid
  2. location - cuisine - budget - no email
  3. location + cuisine - budget - email - valid
  4. location + cuisine - budget - no email

  1. location - out of scope - retry - location - cuisine - budget - email
  2. location - out of scope - deny
  3. cuisine - out of scope - retry - location - cuisine - budget - email
  4. cuisine - out of scope - deny
  
  1. no greet - location - cuisine - budget - email - valid
  2. no greet - location - cuisine - budget - no email

  1. location - invalid - retry - location - cuisine - budget - email
  2. location - invalid - deny
  3. cuisine - invalid - retry - location - cuisine - budget - email
  4. cuisine - invalid - deny

### Pending
  1. conversation dropout
  2. out of scope

### Templates
  1. handle title and payload