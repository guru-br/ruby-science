## Extract Service Object

Service objects encapsulate a single unit of business logic, often an
operation or an interaction between multiple models.

### Uses

* Removes business logic from controllers and models, reducing [large class](#large-class).
* Eliminates [divergent change](#divergent-change) by isolating a single
  operation in its own class.
* Makes operations testable in isolation, reducing slow, brittle integration
  tests.
* Provides a clear boundary for [injecting dependencies](#inject-dependencies).

### Example

When a user signs up for a survey, the controller must create the user's
account, subscribe them to a mailing list, send a welcome email, and log the
event. This logic, when in the controller or the model, violates the [single
responsibility principle](#single-responsibility-principle).

A `SignupService` can encapsulate these steps:

```ruby
# app/services/signup_service.rb
class SignupService
  def initialize(user_params, mailing_list)
    @user_params = user_params
    @mailing_list = mailing_list
  end

  def call
    user = User.create!(@user_params)
    @mailing_list.subscribe(user.email)
    WelcomeMailer.welcome(user).deliver_later
    EventLogger.log("signup", user: user)
    user
  end
end
```

The controller then becomes a thin coordinator:

```ruby
# app/controllers/users_controller.rb
def create
  service = SignupService.new(user_params, MailingList.default)
  @user = service.call
  redirect_to @user
end
```

### Drawbacks

* Service objects can proliferate, leading to an explosion of small classes.
  Be disciplined about which operations warrant their own service.
* Too many service objects can create [shotgun surgery](#shotgun-surgery)
  if business rules change and services need to be updated in lockstep.

### Next Steps

* Look for [duplicated code](#duplicated-code) between service objects and
  extract common behavior into shared modules or base classes.
* Check the controller for remaining [large classes](#large-class) once
  services are extracted.