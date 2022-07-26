Bump Version

Update version in `pubspec.yaml` and in `statsig_metadata.dart`


Validate your changes

```
dart pub publish --dry-run
```

Push to pub.dev
```
dart pub publish
```

Tag the release on Github
```
git tag -a v0.1.1 -m "Bug fixes"
```
Push the release to public Github
```
git push public main v0.1.1
```