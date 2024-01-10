### Set up your routes

You can use an enum, make a few sealed classes, or both.
This doesn't matter. A recommended and simple way is to get started with enums.
Override a `builder` function to link your nodes and widgets.
Optionally, set up a "title" field for any route.

```dart
enum Routes with OctopusRoute {
  home('home', title: 'Home'),
  gallery('gallery', title: 'Gallery'),
  picture('picture', title: 'Picture'),
  settings('settings', title: 'Settings');

  const Routes(this.name, {this.title});

  @override
  final String name;

  @override
  final String? title;

  @override
  Widget builder(BuildContext context, OctopusState state, OctopusNode node) =>
      switch (this) {
        Routes.home => const HomeScreen(),
        Routes.gallery => const GalleryScreen(),
        Routes.picture => PictureScreen(id: node.arguments['id']),
        Routes.settingsDialog => const SettingsDialog(),
      };
}
```

[Example](https://github.com/PlugFox/octopus/blob/master/example/lib/src/common/router/routes.dart)

---

### Create an Octopus instance

Create a router instance.
During `main` initialization or state of the root `App` widget.
To do so, pass a list of all possible routes.
Optionally, set a `defaultRoute` as a route by default.

```dart
router = Octopus(
  routes: Routes.values,
  defaultRoute: Routes.home,
);
```

[Example](https://github.com/PlugFox/octopus/blob/master/example/lib/src/common/router/router_state_mixin.dart)

---

### Pass configuration 

Add configuration from `Octopus.config` to the `WidgetApp.router` constructor.

```dart
MaterialApp.router(
  routerConfig: router.config,
)
```

[Example](https://github.com/PlugFox/octopus/blob/master/example/lib/src/common/widget/app.dart)

