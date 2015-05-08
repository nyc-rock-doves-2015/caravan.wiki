Model tests:
 1. Makes sure there is spec file for your model in the spec/models folder.
    -- if not use: rails g rspec:model ModelName
 2. Setup a factory for your model in spec/factories.
 3. Test if it can be created, edited, deleted, etc.
 4. Test associations if applicable (may have to create a factory for the association or create the associated object and shovel it in by hand after your let() for your model's object.<br>
    example:<br>
    factory :post do<br>
     # ...<br>
      association :author, factory: :user, last_name: "Writely"<br>
    end
 5. Test if it will not be saved if your params are bad.

Controller tests:
 1. Makes sure there is a spec file for your controller in the spec/controllers folder.
    -- it not use: rails g rspec:controller ControllerName