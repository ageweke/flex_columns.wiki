Every field you define on a flex column can be accessed in (potentially) several ways. As an example:

    class User < ActiveRecord::Base
      flex_column :user_attributes do
        field :foo
        field :bar
      end
    end

    my_user = User.find(...)

From always-defined to not-always-defined:

1. **Hash indexing from inside the flex-column object**: always works. Custom methods you define on the flex-column object can always access fields by saying `self[:foo]`, `self[:foo] = 123`, and so on. Hash-indexing is done as a [HashWithIndifferentAccess](http://api.rubyonrails.org/classes/ActiveSupport/HashWithIndifferentAccess.html), so you can use a String or a Symbol, or mix the two. Note that any attributes you haven't declared fields for won't be accessible, even this way; see [unknown JSON keys](wiki/Unknown-Keys) for more details.
1. **Hash indexing from outside the flex-column object**: always works. `my_user.user_attributes[:foo] = 123`, `x = my_user.user_attributes['foo']`, and so on.
1. **Flex-column methods from inside the flex-column object**: always works, unless you [override them](Overriding-Methods). Custom methods you define on the flex-column object can access fields by simply calling a method of the same name: `self.foo = 123`, `self.foo`, and so on.
1. **Flex-columns methods from outside the flex-column object**: works unless you [make them private](wiki/Private-Methods). For example, `my_user.user_attributes.foo = 123`
1. **Model methods from inside the model object**: works unless (a) you [turn off delegation](Controlling-Method-Delegation), (b) your model has a column of the same name as the field in question, or (c) another flex column, declared afterwards (it's "last declaration wins"), has a field of the same name. For example, from a method on `User`, `self.foo = 123`, `x = foo`, and so on.
1. **Model methods from outside the model object**: works unless (a) you [turn off delegation](Controlling-Method-Delegation), (b) your model has a column of the same name as the field in question, (c) another flex column, declared afterwards (it's "last declaration wins"), has a field of the same name, or (d) you [make the methods private](Private-Methods). For example, `my_user.foo = 123`, `x = my_user.foo`, and so on.
1. **Methods included into another class** (using [`include_flex_columns_from`](Including-Columns): works only if you include this flex column into another model class using `include_flex_columns_from`, and then will not work if (a) you [turn off delegation](Controlling-Method-Delegation), (b) your model has a column of the same name as the field in question, (c) another flex column, declared afterwards (it's "last declaration wins"), has a field of the same name, or (d) you [make the methods private](Private-Methods). For example, assuming some model `Admin` that declares `has_one :user`, `my_admin.foo = 123`, `x = my_admin.foo`, and so on.