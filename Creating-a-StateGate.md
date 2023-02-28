### Step 1:

- `include StateGate` within the model class.

### Step 2:

- create the state-### ### gate on the required attribute, defining the individual states and allowed transactions.


### Simple Example
This example creates a minimal state-gate on the `:status` attribute of the Post class,
allowing any state to transition to any other state without restriction.

```ruby
class Post < ActiveRecord::Base
  include StateGate

  state_gate :status do
    state :draft
    state :pending
    state :published
    state :archived
  end
end

Post.new.status  #=> 'draft'

```
