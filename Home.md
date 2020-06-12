Schema-free, structured storage inside a Relational Database Management System (RDBMS). Use a `VARCHAR`, `TEXT`, `CLOB`, `BLOB`, or `BINARY` column in your schema to store structured data in JSON, while still letting you run validations against that data, build methods on top of it, and automatically delegate it to your models. Far more powerful than ActiveRecord's built-in serialization mechanism, `flex_columns` gives you the freedom of  databases without schemas inside a proven RDBMS.

* [Why use `flex_columns`? What does it do?](wiki/Why-Use-flex_columns%3F)
* [What `flex_columns` is NOT good for](wiki/What-flex_columns-Is-Not-Good-For)
* Introduction: [installation](wiki/Installation), [usage](wiki/Usage), [migrating existing JSON columns](wiki/Migrating-Existing-Columns)
* Data Control: [using validations](wiki/Validations), [using "types"](wiki/Types), [ways you can access data](wiki/Data-Access), [column compression](wiki/Compression), [JSON aliases](wiki/JSON-Aliases), [unknown JSON keys](wiki/Unknown-Keys), [column NULLability](wiki/Nullability), [when JSON is written](wiki/Writing), [Change Detection](wiki/Change-Detection)
* Method Semantics: [defining custom methods](wiki/Custom-Methods), [overriding methods](wiki/Overriding-Methods), [controlling method delegation](wiki/Controlling-Method-Delegation), [making methods private](wiki/Private-Methods), [including columns across tables](wiki/Including-Columns)
* API: [bulk operations](wiki/Bulk-Operations), [notifications](wiki/Notifications)
* [Support Matrix](wiki/Support-Matrix), [Running Specs](wiki/Running-Specs)
