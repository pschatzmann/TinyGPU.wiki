
### Sending Pixels to a Real Display

TinyGPU keeps all drawing in memory. After rendering, you can send the raw data to your display driver.

Useful accessors are:

- `data()` for byte-wise access
- `size()` for total byte size

This separation keeps the drawing API independent from any specific display controller or transport.
I added the experiental [DeviceOutput](https://pschatzmann.github.io/TinyGPU/classtinygpu_1_1DeviceOutput.html) class should should support different output devices.


### Rendering as H264

With the help of the [ESP32S3-H264 library](https://github.com/pschatzmann/ESP32S3-h264) you can view the output on the screen: 

![Watch Wireframe](docs/rotating-cube.gif)