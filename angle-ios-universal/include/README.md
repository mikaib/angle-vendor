# ANGLE Headers for iOS

These headers are organized in a standard structure for cross-platform consistency.

## Usage in Cross-Platform Code

For cross-platform code that needs to compile on multiple platforms (Windows, macOS, iOS),
include these headers as follows:

```c
#include <EGL/egl.h>
#include <GLES2/gl2.h>
```

## Integration with Xcode

1. Add this include directory to your Header Search Paths
2. Link against the ANGLE XCFrameworks (libEGL.xcframework and libGLESv2.xcframework)

## Alternative Usage for iOS-only Code

For iOS-only code, you can also use the framework-style includes:

```objc
#import <libEGL/egl.h>
#import <libGLESv2/gl2.h>
```

Both approaches will work, but the first is recommended for cross-platform consistency.
