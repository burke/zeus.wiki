```ruby
# ./Gemfile
gem 'factory_girl_rails', require: false
```

```ruby
# ./spec/spec_helper.rb
require 'factory_girl'
```

```ruby
# ./custom_plan.rb
require 'zeus/rails'

class CustomPlan < Zeus::Rails
  def test
    require 'factory_girl'
    FactoryGirl.reload
    super
  end
end

Zeus.plan = CustomPlan.new
```