#### Simple

```dart
var file = File("file/path");
Uint8List original = file.readAsBytesSync(); 

Uint8List obfuscated = Stringcare.obfuscateData(original);
file.writeAsBytesSync(obfuscated);

Uint8List revealed = Stringcare.revealData(obfuscated);
file.writeAsBytesSync(revealed);
```

#### With extra keys
```dart
String p1 = "dsgfjkbndsgfbldsgbdjns";
String p2 = "sfvsfdgvsdfvsfdvsfvsrf";
String p3 = "dtlbkjdnsfvsftrglbjknd";

var file = File("file/path");
Uint8List original = file.readAsBytesSync(); 

Uint8List obfuscated = Stringcare.obfuscateDataWith([p2, p1, p3], original);
file.writeAsBytesSync(obfuscated);

Uint8List revealed = Stringcare.revealDataWith([p1, p3, p2], obfuscated);
file.writeAsBytesSync(revealed);
```