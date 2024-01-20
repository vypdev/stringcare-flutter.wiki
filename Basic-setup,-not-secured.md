> Remember that this tutorial allows you to implement the dependency in a basic way, so the encryption keys are public and your resources may be compromised.

```yaml
dependencies:
  stringcare: ^0.1.0                            # android   ios   linux   macos   web   windows
```

Due to some limitations when adding the C++ file to the iOS and macOS runner targets you need to clone the repository.

### iOS and macOS setup

Add the C++ file to the `Runner` targets.

You can locate the `stringcare.cpp` file in your cloned repository:

```
stringcare/ios/Classes/stringcare.cpp
```

If XCode ask for include the `Runner-Bridging-Header.h` file to the project, do it.

![setup](https://github.com/StringCare/stringcare/raw/master/images/ios_macos_setup.png?raw=true)
