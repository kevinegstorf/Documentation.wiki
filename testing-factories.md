```bash
rails c -e test
```
example factory:
```ruby
FactorGirl.create(<add symbol of created factory>)
```

so for example factory 

```ruby
FactoryGirl.define do
  factory :post do
    date Date.today
    rationale Faker::Lorem.words(4)
  end
```

would be 

```ruby
FactorGirl.create(:post)
```