While the `cogent3.app` module is listed as alpha level -- and thus backwards incompatible changes are possible, we are now at the point where this is true.

As of time of writing (22 Aug 2022) composable apps are defined by inheriting from a class `cogent3.app.composable.Composable`. We are developing a more flexible approach to defining composability. Specifically, a class decorator plus type hints. This approach eliminate the need for inheritance and simplifies the code a developer needs to write. This code is currently being developed in the composable_refactor` branch. Because this is quite a significant change we cannot support both styles. The plan is to provide simplified steps for porting existing apps.

Stay tuned for examples being posted here!

