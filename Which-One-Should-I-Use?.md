Let's assume you are building an app and there is two scenarios:
- `Scenario 1`: You want to make your footer become visible slowly when it is shown by the user only once. In this case `minimal` is your pick to go. Since you want the animation to be triggered only once.
- `Scenario 2`: You have a component containing billing cards and you want to change its shadow each time it's on the viewport. In this case you have to go with `standard`.

> *There are also a lot of differences in their architecture and the way they handle props, triggers, etc. For more information visit API pages.*