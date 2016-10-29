# Knowledge processing machine

**Content**
* [ScModule](#scmodule)
* [ScAgent](#scagent)
* [ScWait](#scwait)

Knowledge processing machine (KPM) - is a set of modules. Each module contains implementation of sc-agents. Also they can contains any other functions and classes, than used by sc-agents implementation.

## ScModule

Module - is a dynamic library. That implement specified module class.
To create module you need to do next steps:

 1. Create directory for you module in sc-kpm. For example: `sc-kpm/nl`;
 2. Go to created directory;
 3. Create file `CMakeLists.txt` with content (replace nl (module name) to yours one:

**CMakeLists.txt**
```bash
 set(SC_IOT_SRC "${SC_KPM_ROOT}/nl")

set(SOURCES
	"nl.cpp"
)
set(HEADERS
	"nl.hpp"
)

include_directories(${SC_IOT_SRC} ${SC_MEMORY_SRC} ${GLIB2_INCLUDE_DIRS})

add_library (nl SHARED ${SOURCES} ${HEADERS})
add_dependencies(nl sc-memory-cpp sc-kpm-common)
target_link_libraries(nl sc-memory-cpp sc-kpm-common)

sc_codegen(nl ${SC_IOT_SRC})
```

After that you need to create two files (cpp, hpp):

**nl.hpp**

```cpp
#pragma once

#include "sc_memory.h"
#include "wrap/sc_module.hpp"

#include "nl.generated.hpp"

class nlModule : public ScModule
{
  SC_CLASS(LoadOrder(11))
  SC_GENERATED_BODY()

  sc_result initializeImpl();
  sc_result shutdownImpl();
};
```

**nl.cpp**

```cpp
#include "nl.hpp"

SC_IMPLEMENT_MODULE(nlModule)

sc_result nlModule::initializeImpl()
{
  return SC_RESULT_OK;
}

sc_result nlModule::shutdownImpl()
{
  return SC_RESULT_OK;
}
```

## ScAgent

To create sc-agent implementation you need:
1. create source and header file for sc-agent implementation
2. add created files into `CMakeLists.txt`

**CMakeLists.txt**
```bash
...

set(SOURCES
  "nl.cpp"
  "nlApiAi.cpp"
)
set(HEADERS
  "nl.hpp"
  "nlApiAi.hpp"
)

...
```

**nlApiAi.hpp**
```cpp
#pragma once

#include "wrap/kpm/sc_agent.hpp"
#include "nlApiAi.generated.hpp"

namespace nl
{
  class AApiAiParseUserTextAgent : public ScAgentAction
  {
    SC_CLASS(Agent, CmdClass("command_process_user_text_message"))
    SC_GENERATED_BODY()
  };
}
```

**nlApiAi.cpp**
```cpp
#include "nlApiAi.hpp"

namespace nl
{
  SC_AGENT_ACTION_IMPLEMENTATION(AApiAiParseUserTextAgent)
  {
    // implement agent logic there
    return SC_RESULT_ERROR;
  }
}
```

**SC_AGENT_ACTION_IMPLEMENTATION** - is a macros that insert generated code an minimize work. You just insert this one (with class name as parameter), and implement it like a function. During implementation you can use such variables:
* `requestAddr` - `ScAddr` of command (action) instance that was initiated;
* `resultAddr` - `ScAddr` of sc-structure that designate command (action) result;
* `mMemoryCtx` - memory context that can be used to work with `ScMemory`.

If sc-agent finished work without any errors, then it must return `SC_RESULT_OK`, otherwise - one of code error `SC_RESULT_ERROR_...`

**It's important:**
* All sc-agents class names must to be started with A symbol;
* You can implement more than one `ScAgent` class in on source/header file;
* Don't use any other memory contexts instead of `mMemoryCtx` in `ScAgent` implementation;
* You need always include `<you_header>.generated.hpp` file into your header, if you have any metadata. This include must be a last one in a file.

## ScWait
This type of objects used to wait until some event emits. It usually used, when on of an `ScAgent` want to wait result of another one. There are next kind of `ScWait` objects:
* `ScWait` - simple wait objects, that wait until simple event emits. You can see the list of this events in the Class propertires table (Event property);
* `ScWaitCondition` - wait object, that wait until simple event emits and specified conditional check returns true. Another words, this works like an `ScWait`, but return control flow if special condition function returns true;
* `ScWaitConstruction` - wait object, that wait until specified construction would be appeared in a memory. **(Not implemented yet)**

There are some examples of usage for specified `ScWait` objects:

**Wait input edge into addr**
```cpp
ScWait<ScEventAddInputEdge> waiter(ctx, addr);
waiter.Wait();
```

**Wait input edge into addr, with condition**
```cpp
auto check = [](const ScAddr & addr, const ScAddr & arg) {
  ... // check condition there
  return false; // return true or false depending on condition
};
ScWaitCondition<ScEventAddInputEdge> waiter(ctx, addr, SC_WAIT_CHECK(check));
waiter.Wait();
```
