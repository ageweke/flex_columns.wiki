`flex_columns` lets you "type" fields in flex columns using syntax similar to that for a database column in a migration. Under the covers, this does nothing more (or less) than declaring ActiveModel validations for the fields in question; it's simply a less-verbose, more convenient way of adding validations.

For example, the following code:

    class User < ActiveRecord::Base
      flex_column :user_attributes do
        field :desired_emails_per_week, :integer, :null => false
        field :nickname, :string
        field :last_logged_in_at, :timestamp
        field :is_admin, :boolean, :null => false
      end
    end

is exactly equivalent to this code:

    class User < ActiveRecord::Base
      flex_column :user_attributes do
        field :desired_emails_per_week
        field :nickname
        field :last_logged_in_at
        field :is_admin
      end

      validates :desired_emails_per_week, :numericality => { :only_integer => true }
      validates :desired_emails_per_week, :presence => true
      validates_each :nickname do |record, attr, value|
        record.errors.add(attr, "must be a String") if value && (! value.kind_of?(String)) && (! value.kind_of?(Symbol))
      end
      validates_each :last_logged_in_at do |record, attr, value|
        record.errors.add(attr, "must be a Time or DateTime") if value && (! value.kind_of?(Time)) && (! value.kind_of?(DateTime))
      end
      validates :is_admin, :presence => true
      validates :is_admin, :inclusion => { :in => [ true, false, nil ] }
    end
