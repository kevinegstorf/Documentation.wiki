```bash
rails c -e test
```
example factory:
```
FactorGirl.create(<add symbol of created factory>)
```

so for example factory 

```
FactoryGirl.define do
  factory :post do
    date Date.today
    rationale Faker::Lorem.words(4)
  end
```

would be 

```
FactorGirl.create(:post)
```