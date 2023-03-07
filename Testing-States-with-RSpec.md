## testing states:

### require the helper
Include the RSpec test helpers:

```ruby
require 'state_gate/rspec'
```

### test the states
The RSpec matcher `have_states` tests the defined states for a given attribute.


> With the follow configuration...

```ruby
class Post < ActiveRecord::Base
  include StateGate

  state_gate :status do
    state :draft
    state :pending
  end
end
```

> ...it passes with the correct states and attribute.

```ruby
expect(Post).to have_states(:draft, :pending).for(:status)
#=> success
```

> ...it fails with a missing state.

```ruby
expect(Post).to have_states(:pending).for(:status)
#=> fails: ':draft is also a valid state for #status.'
```

> ...it fails with a non-defined state.

```ruby
expect(Post).to have_states(:draft, :pending, :dummy).for(:status)
#=> fails: ':dummy is not a valid state for #status.'
```


> ...it fails with the wrong attribute.

```ruby
expect(Post).to have_states(:draft, :pending).for(:category)
#=> fails: 'no state_gate is defined for #category.'
```


