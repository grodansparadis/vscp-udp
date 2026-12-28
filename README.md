# vscp-udp

**Documentation:** <https://docs.vscp.org/>

VSCP UDP examples for Linux and Windows. Should work on MacOS too.

## [sender](./sender/README.md)
This program can be used to send VSCP events using UDP to specific address or by broadcast.
Events can be sent unencrypted or encrypted with AES-128, AES-192 or AES-256.

## [listner](./listner/README.md)
Receive VSCP events on UDP. Received events can be encrypted with AES-128, AES-192, AES-256 or be sent unencrypted.

## Build

### Linux
```bash
mkdir build
cd build
cmake ..
make
```

Instead of "make" you can also use "cmake --build . --config Release" to build the project.

### Windows
```bash
mkdir build
cd build
cmake ..
cmake --build . --config Release
```
### MacOS
```bash
mkdir build
cd build
cmake ..
cmake --build . --config Release
```

## Tools
  * tcpdump -n udp port 9598
  * tcpdump -i eth0 -s0 -vv host 224.0.23.158
  * https://github.com/UltraMessaging/mtools
  * Send message "echo "hello" | nc -u 127.0.0.1 33333"
