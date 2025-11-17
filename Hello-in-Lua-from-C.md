Our first tutorial, a ... Weird "hello world" !

Used functions:

- YumSubsystem *YumSubsystem_new(void); Creates a new YumSubsystem (you have to free it !)
- void YumSubsystem_delete(YumSubsystem *s); Deletes a YumSystem (stops all running processes !)
- uint64_t YumSubsystem_newState(YumSubsystem *s, int32_t lstdlibs); Creates a new Lua state
- int32_t YumSubsystem_isValidUID(YumSubsystem *s, uint64_t uid); Checks if the given UID is valid
- int32_t YumLuaSubsystem_load(YumSubsystem *s, uint64_t uid, const char *src, int32_t isFile) Loads or a file or string !

## Code for pure C

```c
#include <stdio.h>
#include <stdint.h>

#include "inc/yum.h"

int main ( void ) {

  YumSubsystem *subsystem = YumSubsystem_new();

  uint64_t uid = YumSubsystem_newState(subsystem, 1); // 1 -> Lua libraries, 0 -> no library

  if (!YumSubsystem_isValidUID(subsystem, uid)) {
    perror("Sorry ! I got invalid UID, I cannot follow this tutorial anymore ...");
    return YUM_ERROR;
  }

  const char *code = "print('Hello, world, from Lua, loaded in C haha !')";
  YumLuaSubsystem_load(subsystem, uid, code, 0);

  YumSubsystem_delete(subsystem);

  return 0;
}
```

Compile by linking against your yum library, and tada ! 
You should get something like:

```bash
Hello, world, from Lua, loaded in C haha !
yum: destroying lua_State 0x000000x105c8e388
```

## C++ code

Sadly, we are working on ! But soon, promise !
