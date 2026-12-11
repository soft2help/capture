# Capture

Take a picture of the office whiteboard with the security camera that was
already looking at it, straightened, with one key press.

| The camera sees | You get |
|---|---|
| ![Camera view with the four corners selected](docs/selectPointsAreaCapture.png) | ![Cropped and straightened whiteboard](docs/cropAndSaveConfigurationsCapture.png) |

## Why

After every brainstorming session someone had to photograph the whiteboard with
their phone and then upload it to a shared folder. We already had an IP camera in
the office with the whiteboard in view. It was off to one side, so the picture
needed perspective correction too.

Capture is a JavaFX tray application that does that: it grabs one frame from the
camera stream, crops it, corrects the perspective and saves it.

## Status

Written in 2021 for Windows, with Java 16. It is not actively maintained. The
parts worth borrowing are small:

- [`CaptureImage.java`](src/main/java/com/s2h/capture/Helpers/CaptureImage.java):
  one frame from an RTSP stream with FFmpeg, and the ImageMagick perspective
  distortion
- [`KeyListener.java`](src/main/java/com/s2h/capture/Helpers/KeyListener.java):
  global keyboard shortcuts with JNativeHook

The core of it is two commands:

```bash
ffmpeg -y -i rtsp://CAMERA -vframes 1 frame.jpg

# each pair of points is "where the corner is" and "where it should go"
convert frame.jpg -matte -virtual-pixel transparent \
  -distort Perspective 'x1,y1 X1,Y1  x2,y2 X2,Y2  x3,y3 X3,Y3  x4,y4 X4,Y4' \
  board.jpg
```

## Requirements

- Windows
- `ffmpeg` and `convert` on the `PATH`. The
  [ImageMagick installer](https://imagemagick.org/script/download.php) provides
  both if you tick FFmpeg and the legacy utilities
- [JDK 16](https://adoptium.net/) and Maven
- [JavaFX 16](https://gluonhq.com/products/javafx/), SDK and jmods, only to run
  the jar outside Maven or to build the installer

## Run

```bash
mvn clean javafx:run
```

Or build a jar and run it:

```bash
mvn clean compile jar:jar
java --module-path /path/to/javafx-sdk-16/lib --add-modules javafx.controls,javafx.fxml -jar target/capture-1.0.jar
```

The app starts as an icon in the system tray.

![Tray icon](docs/startCapture.png)

## Set it up

Right click the tray icon.

![Tray menu](docs/menuCapture.png)

### 1. Crop Settings

Enter the camera address, for example `rtsp://user:password@192.168.1.10`.

![Crop settings](docs/cropSettingsCapture.png)

If you do not know the crop coordinates, click **need help**, get an image, mark
the four corners with the mouse, click **Crop** and save.

![Need help window](docs/needHelpCapture.png)

### 2. Global Settings

Enable the captures you want and choose a shortcut, a file name prefix and a
folder for each. They are all disabled until you do.

| Capture | Saves | Default key |
|---|---|---|
| All | Original and cropped | F10 |
| Complete | Original only | F11 |
| Cropped | Cropped only | F12 |

![Global settings](docs/globalSettingsCapture.png)

### 3. Capture

Press the shortcut, or use **Take a Capture** in the menu. **Manual Crop** lets
you pick the folders each time. The cropped image is only produced if cropping is
enabled in Crop Settings.

![Manual capture](docs/manualCapture.png)

Settings are stored in `.soft2help/capture/config.properties` inside your user
folder. The camera address, password included, is saved there in plain text, so
give the camera an account of its own.

## Windows installer

`installer/generateWindowsInstaller.ps1` builds MSI packages in English and
Spanish with `jlink` and `jpackage`. It needs
[WiX Toolset 3.11](https://github.com/wixtoolset/wix3/releases) and the Windows
SDK. Edit the JDK and JavaFX paths at the top of the script, then run it from the
`installer` folder.

---

Made at [Soft2Help](https://soft2help.net).

## License

MIT, see [LICENSE](LICENSE). Files that carry their own header (a Gluon FXML template and a Microsoft installer script) keep that license.
