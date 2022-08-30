## Reference
header: Age/EntryPoint.h

Contains entry point for an AGE application.
Defines `main()` function for startup of an application.

Example of usage:
``` c++
// my-project/src/main.cpp

// This header includes EntryPoint.h along with everything else necessary for the AGE application execution
#include "Age.h"

class MyApp : public AGE::Application {
  //Your overrides here.
}

AGE::Application* CreateApplication() {
  return new MyApp{};
}

// and then EntryPoint's main will hook up and intialize all the systems needed for execution,
// create MyApp instance with defined here CreateApplication function
// and call MyApp::Run()
// after MyApp::Run() finishes its execution it will delete app from memory and shutdown the app
```

See also: [Age.h](https://github.com/nightingazer/AGE/wiki/Age.h)