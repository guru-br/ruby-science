## Premature Optimization

Optimizing code before understanding whether the optimization is needed adds
complexity without proven benefit.

### Symptoms

* Complex caching strategies introduced before performance issues are observed.
* Database queries are "optimized" with includes, joins, or counter caches
  before profiling reveals a bottleneck.
* Custom data structures or algorithms replace simpler, idiomatic solutions
  without evidence that the simpler solution is too slow.
* Tests and code become harder to understand due to optimization layers.

### Example

This controller eagerly loads multiple associations to avoid N+1 queries,
even though the index page is rarely visited:

```ruby
# app/controllers/dashboards_controller.rb
def show
  @user = current_user
  @posts = Post.where(user: @user)
    .includes(:comments, :likes, :tags, :attachments)
  @stats = DashboardStats.new(@user).calculate
end
```

The developer added `includes` for every possible association upfront,
anticipating that views might reference them. In practice, the view only
uses `comments` and the extra includes add memory pressure and slow down
the query.

### Solutions

* Measure first using tools like `rack-mini-profiler`, `scout`, or `skylight`.
* Optimize only when a specific bottleneck has been identified.
* Revert optimizations that no longer serve a clear purpose.

### Prevention

Follow the [single responsibility principle](#single-responsibility-principle)
to keep classes small enough that optimization decisions can be made in
isolation. Let profiling data guide your decisions rather than predicting
where bottlenecks will occur.