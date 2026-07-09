## Data Clump

Data Clumps occur when the same group of data items (fields, parameters,
or variables) appear together across multiple places in a codebase.

### Symptoms

* The same set of parameters are passed to several methods.
* Several classes have the same or similar sets of attributes.
* You find yourself repeatedly grouping the same fields together in
  data structures like hashes or arrays.

### Example

A survey application repeatedly passes `first_name`, `last_name`, and
`email` together across multiple methods:

```ruby
class SurveyReport
  def generate(user, start_date, end_date)
    # ...
  end

  def send_to(email)
    # ...
  end
end

class Invitation
  def self.create(first_name, last_name, email, survey)
    # ...
  end

  def send_notification(first_name, last_name, email)
    # ...
  end
end
```

The clump of `first_name`, `last_name`, and `email` appears across
`SurveyReport` and `Invitation`, signaling that these fields belong
together as a concept.

### Solutions

* [Extract value object](#extract-value-object) to group the clump into a
  single class with a meaningful name.
* [Introduce parameter object](#introduce-parameter-object) when the clump
  appears as method parameters.

### Prevention

* Watch for clumps during code review. When you see the same three fields in
  a row more than once, ask whether they form a concept.
* Adhere to the [single responsibility principle](#single-responsibility-principle);
  clumps often indicate a missing abstraction.