# Meta programming

**Content**
* [Syntax](#syntax)

There is a code generator that allows to create some common code by using metadata. It runs before code compilation and generate files with a name `<header_name>.generated.<header_extension>`.
For example if you run it for a file `text.h` it would produce a file `text.generated.h`

To make a metadata for you code you can use this set of macros:
* **SC_CLASS** - allows you to specify metadata for a class;
* **SC_GENERATED_BODY** - macros that need to be used after **SC_CLASS**, because it would be replaced in during compilation time with generated declaration for this class;
* **SC_PROPERTY** - allows to specify metadata for members of a class (including static members).

> You should to specify **SC_CLASS** and **SC_GENERATED_BODY** for all child classes of *ScObject*

## Syntax
There is a syntax rule that used for a metadata specification:
```
[<PropertyName> [ (<PropertyValue>, <PropertyValue>, ...) ] ], …
```

For example:

```cpp
SC_CLASS(Agent, CmdClass("command_update_power_usage"))
```

```cpp
SC_CLASS(CmdClass("command_generate_text_from_template"), Agent)
```

```cpp
SC_PROPERTY(Keynode("nrel_real_energy_usage"), ForceCreate)
```

```cpp
SC_CLASS(Agent, Event(ActionManager::msActionPeriodical, SC_EVENT_ADD_OUTPUT_ARC))
```
