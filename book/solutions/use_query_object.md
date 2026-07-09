## Use Query Object

Query objects encapsulate a database query or a set of related queries into
a reusable class. They keep complex queries out of models and controllers.

### Uses

* Eliminates [large classes](#large-class) by removing query logic from
  models.
* Removes [duplicated code](#duplicated-code) when the same query is
  composed in different ways across the application.
* Prevents [feature envy](#feature-envy) by keeping query logic with the
  data it retrieves.
* Makes complex queries testable without loading the full model's
  dependencies.

### Example

The `Survey` model accumulates scopes for finding surveys in various states:

```ruby
# app/models/survey.rb
class Survey < ApplicationRecord
  scope :active, -> { where(archived: false, published: true)
    .where("expires_at > ?", Time.current) }
  scope :for_user, ->(user) { joins(:memberships)
    .where(memberships: { user_id: user.id }) }
  scope :recently_closed, -> { where(archived: false, published: true)
    .where("expires_at BETWEEN ? AND ?", 30.days.ago, Time.current) }
end
```

A query object extracts these into a focused class:

```ruby
# app/queries/visible_surveys.rb
class VisibleSurveys
  def initialize(user:)
    @user = user
  end

  def call
    Survey.joins(:memberships)
      .where(memberships: { user_id: @user.id })
      .where(archived: false, published: true)
      .where("expires_at > ?", Time.current)
      .order(created_at: :desc)
  end
end
```

Now the controller uses a clear, intention-revealing interface:

```ruby
class SurverysController < Application
  def index
    @surveys = VisibleSurveys.new(user: current_user).call
  end
end
```

### Drawbacks

* A query object can be overkill for a simple scope that is only used in
  one place. Reserve query objects for queries that have at least two of:
  complexity, reuse, or multi-table joins.

### Next Steps

* Once query objects are extracted, check whether the model's scopes can
  be removed.
* If a query object grows too large, consider splitting it into multiple
  smaller query objects that can be composed.