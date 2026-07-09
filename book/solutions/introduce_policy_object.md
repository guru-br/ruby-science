## Introduce Policy Object

Policy objects encapsulate authorization or business rules into a single
class. They remove conditional logic from controllers, models, and views.

### Uses

* Eliminates [divergent change](#divergent-change) by centralizing rules
  that would otherwise be scattered across the codebase.
* Removes [duplicated code](#duplicated-code) when the same authorization
  check appears in multiple layers.
* Reduces [large classes](#large-class) by extracting rule-heavy conditionals.
* Makes authorization logic testable in isolation.

### Example

Before extracting a policy, authorization logic is spread across the
controller and view:

```ruby
# app/controllers/invitations_controller.rb
class InvitationsController < ApplicationController
  def new
    @survey = Survey.find(params[:survey_id])
    if @survey.closed? || @survey.archived? ||
       !@survey.members.include?(current_user)
      redirect_to surveys_path,
        alert: "You cannot send invitations for this survey."
    end
  end
end
```

A policy object centralizes these rules:

```ruby
# app/policies/invitation_policy.rb
class InvitationPolicy
  def initialize(user, survey)
    @user = user
    @survey = survey
  end

  def can_send?
    @survey.open? && @survey.members.include?(@user)
  end

  def can_view?
    @survey.publicly_visible? || @survey.members.include?(@user)
  end
end
```

The controller becomes simpler:

```ruby
# app/controllers/invitations_controller.rb
class InvitationsController < ApplicationController
  def new
    @survey = Survey.find(params[:survey_id])
    policy = InvitationPolicy.new(current_user, @survey)

    unless policy.can_send?
      redirect_to surveys_path,
        alert: "You cannot send invitations for this survey."
    end
  end
end
```

### Drawbacks

* Creating a policy class for every model can result in too many classes.
  Consider grouping related policies into fewer classes or using a generic
  authorization library like Pundit or CanCanCan.
* Policies can themselves become [large classes](#large-class) if they
  accumulate too many rules.

### Next Steps

* Check whether the policy object duplicates logic that already exists in
  the model and remove the model's duplicate.
* Extract a separate policy for each distinct concern (e.g., viewing vs.
  editing) to keep each policy focused on a single responsibility.