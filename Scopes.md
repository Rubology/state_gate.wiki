## default scopes:

By default two ActiveRecord::Scope are created for each state, making searching
by state super easy.

> One scope will select all records that match the state...

```ruby
scope :draft, ~>{ where(status: 'draft') }
```

> ...and the other will select all records that do __not__ match the state.

```ruby
scope :not_draft, ~>{ where.not(status: 'draft') }
```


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

draft_post     = Post.create
published_post = Post.create(status: :force_published)

Post.draft.include?(draft_post)          #=> true
Post.draft.include?(published_post)      #=> false

Post.not_draft.include?(draft_post)      #=> false
Post.not_draft.include?(published_post)  #=> true
```
</details>


## no scopes:

> Scopes can be turned off with the `no_scopes` option

```ruby
class Post < ActiveRecord::Base
  include StateGate

  state_gate :status do
    state :draft
    state :pending
    state :published
    state :archived

    no_scopes
  end
end

Post.draft  #=> <NoMethodError>
```
