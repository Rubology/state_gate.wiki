## testing states:

Rspec matcher `have_states` tests the defined states for a given attribute.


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


<a name='testing-transitions'></a>
## testing transitions:

RSpec matcher `allow_transitions_on` tests the transitions for a given
attribute state.


> With the follow configuration...

```ruby
class Post < ActiveRecord::Base
  include StateGate

  state_gate :status do
    state :draft
    state :pending
    state :published
    state :archived

    make_sequential
  end
end
```

> ...it passes with the correct transitions for the state.

```ruby
expect(Post).to allow_transitions_on(:status).from(:draft).to(:pending)
#=> success

expect(Post).to allow_transitions_on(:status).from(:pending).to(:draft, :Published)
#=> success
```

> ...it fails with a missing transition.

```ruby
expect(Post).to allow_transitions_on(:status).from(:pending).to(:Published)
#=> fails: ':pending is allowed to transition from :pending to :draft.'
```

> ...it fails with a non-defined transition.

```ruby
expect(Post).to allow_transitions_on(:status).from(:draft).to(:pending, :dummy)
#=> fails: '#status does not transition from :draft to :dummy.'
```


> ...it fails with the wrong attribute.

```ruby
expect(Post).to allow_transitions_on(:dummy).from(:pending).to(:draft, :Published)
#=> fails: 'no state_gate is defined for #dummy.'
```
