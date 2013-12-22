```ruby
# ./spec/spec_helper.rb
def zeus_running?
  File.exists? '.zeus.sock'
end

unless zeus_running?
  Dir[Rails.root.join('spec/support/**/*.rb')].each { |f| require f }
end
```

```ruby
# ./custom_plan.rb
require 'zeus/rails'

class CustomPlan < Zeus::Rails
  def test
    Dir[Rails.root.join('spec/support/**/*.rb')].each { |f| require f }
    super
  end
end

Zeus.plan = CustomPlan.new
```