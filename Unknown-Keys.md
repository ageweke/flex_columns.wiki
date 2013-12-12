When `flex_columns` reads a chunk of JSON from the database, that JSON may contain keys that aren't declared as fields in the flex column in the code.

What, then?

By default, `flex_columns` will preserve this data. You won't be able to access it from your code, but it will get saved back out along with the data you can access when you save that object. This is done for safety: deleting unknown data is a pretty intense thing to do!

However, this can also create cruft. If you periodically remove fields from your flex-column definition because they're no longer used, that data will still be stored in the database, and will never disappear.

If you pass `:unknown_fields => :delete` to the declaration of a flex column, then any unknown data will be *deleted* from that JSON hash when it's saved. Obviously, be careful with this tool, but, in a live system, it can be very useful to keep your data of high quality and avoid accumulating cruft.

Important note: `flex_columns` is careful not to parse JSON until it's actually needed. As such, if you simply load a row of a model with a flex-column in it, but don't read or write from the flex column, and save it back out again, nothing will change &mdash; `flex_columns` never actually parsed the JSON at all, let alone changed it. If you call `#check!` on the flex-column itself (_e.g._, `my_user.user_attributes.check!`), then the JSON will be parsed if it hasn't yet, and any unknown columns will be removed when you save it back out. (`#check!` is otherwise very deliberately a no-op method, so it changes nothing else and is safe to call at any point.)
