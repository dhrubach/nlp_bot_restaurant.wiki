## Actions
  1. ~~send email~~
  2. ~~custom action - restart~~
  3. ~~handle budget inside restaurant search~~
  4. override action_default_fallback

## Stories

### Completed
#### Complete conversations -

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

#### Incomplete conversations -

  1. greet - drop with bye
  2. no greet - location - drop with bye
  3. no greet - location - invalid - drop with bye
  4. no greet - location - invalid - retry - location - cuisine - budget - email - drop with bye
  5. no greet - location - invalid - retry - location - cuisine - drop with bye
  6. no greet - location - invalid - retry - location - drop with bye
  7. greet - location - drop with bye
  8. no greet - location - invalid - retry - location - cuisine - budget - email - drop with bye
  9. greet - out of scope - end
  10. no greet - location - out of scope - retry - end
  11. no greet - location - invalid - retry - location - cuisine - budget - email - out of scope - end
  12. greet - location - invalid - retry - out of scope - end
  13. no greet - location - cuisine - budget - email - out of scope - end

### Templates
  1. handle title and payload