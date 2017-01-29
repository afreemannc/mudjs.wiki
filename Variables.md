The variables class provides a simple way for modules to store and retrieve data without having to resort to defining a custom database table. Note this is intended for simple configuration settings and the like. For more complex data or instances where data may relate to existing tables creating a separate table is recommended.

Usage:

To set a variable:

`Variables.set(<var name>, <var value>);`

To retrieve a variable:

`Variables.get(<var name>);`

