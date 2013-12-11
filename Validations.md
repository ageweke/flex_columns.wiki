`flex_columns` is designed to give you "as much schema as you want, but no more". As a result, by default, it allows you to store any data you want in each field. However, you can constrain this using the exact same way you constrain it in any ActiveRecord model: using (ActiveRecord validations)[http://edgeguides.rubyonrails.org/active_record_validations.html]. `flex_columns` also provides a ["types"](Types) shorthand that declares validations for you based on migration-style syntax.

You can declare validations either inside the flex column or outside; either will work, and, if both are declared, they will both apply:

    class User < ActiveRecord::Base
      flex_column :preferences do
        field :max_number_of_emails_per_week
        field :background_color

        validates :max_number_of_emails_per_week, :numericality => { :greater_than_or_equal_to => 0 }
        validates :background_color, :inclusion => { :in => %w{red blue green} }
      end

      validates :max_number_of_emails_per_week, :numericality => { :less_than_or_equal_to => 20 }
    end

    user = User.new
    user.max_number_of_emails_per_week = 40
    user.background_color = "yellow"

    user.save                          # => false
    user.valid?                        # => false
    user.errors.keys                   # => [ 'max_number_of_emails_per_week', 'user_attributes.background_color' ]
    user.errors[:max_number_of_emails_per_week] # => [ 'must be less than or equal to 20' ]
    user.errors[:'user_attributes.background_color'] # => [ 'must be in the list' ]

Note the distinction above between error keys that are prefixed with `user_attributes.` and those that aren't; the former come from validations declared within the flex column, and the latter from validations declared directly within the `User` class. This is related to another point: **in order to declare validations outside of the flex-column definition, those attributes must be exposed directly on the outer class**. 