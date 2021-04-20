#### Simple

```dart
String obfuscated = Stringcare.obfuscate("hello there 😀");
String revealed = Stringcare.reveal(obfuscated);

print(revealed); // prints "hello there 😀"
```

#### With extra keys
```dart
String p1 = "dsgfjkbndsgfbldsgbdjns";
String p2 = "sfvsfdgvsdfvsfdvsfvsrf";
String p3 = "dtlbkjdnsfvsftrglbjknd";

String obfuscated = Stringcare.obfuscateWith([p2, p1, p3], "hello there 😀");
String revealed = Stringcare.revealWith([p1, p3, p2], obfuscated);

print(revealed); // prints "hello there 😀"
```