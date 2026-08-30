
### Sending Pixels to a Real Display

TinyGPU keeps all drawing in memory. After rendering, you can send the raw data to your display driver.

Useful accessors are:

- `data()` for byte-wise access
- `size()` for total byte size

This separation keeps the drawing API independent from any specific display controller or transport.
I added the experiental [DeviceOutput](https://pschatzmann.github.io/TinyGPU/classtinygpu_1_1DeviceOutput.html) class should should support different output devices.

The DeviceOutput requires a [DisplayDriver](https://pschatzmann.github.io/TinyGPU/classtinygpu_1_1DisplayDriver.html): This is described in the [next chapter](https://github.com/pschatzmann/TinyGPU/wiki/Display-Drivers).


### Rendering as H264

With the help of the [codec-h264-ESP32S3](https://github.com/pschatzmann/codec-h264-ESP32S3) library] you can view the output on the screen by rendering the output on an ESP32-S3.

See [this example](https://github.com/pschatzmann/TinyGPU/blob/main/examples/wireframe-cube-h264/wireframe-cube-h264.ino)
 

