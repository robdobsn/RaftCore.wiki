> Raft applications are configured using JSON.

For example, all of the system-modules (which are the top-level modules in a Raft-based application) are configured using JSON.
Raft supports multiple levels of configuration:
* default-level ... a constant (in Flash memory) JSON string which provides the default (fall-back) configuration for all of the system elements in the case where there isn't a more specific configuration override.
* sys-type-level ... a JSON string which may completely define the system configuration (i.e. entirely override the default-level configuration) or may only override a small part of it or none at all.
* local-mutable-level ... a JSON string which overrides a small part of the system configuration and is localised to a specific system-module.
Configuration of system-module involves extraction of the specific part of the overall JSON configuration string - i.e. just the part which relates to that system-module. This part is itself a JSON string.
This is achived by specifying the JSON path of the system-module which, by convention, is simply the name of the system-module (as defined when the system-module is constructed).
Once the JSON string for the system-module has been isolated, the individual configuration parameters are specified by the keys and values in this JSON string.
So, for instance, if a GPIO pin is to be specified it might be done using the following JSON:

`{
  "ExampleSysMod": {
    "ExampleGpioPin": 4,
    "OtherConfigValue": "Example"
  }
}`

And inside the code for the system-module called "ExampleSysMod" the configuration for the GPIO pin can be accessed using the code:

`int exampleGpioPin = config.getLong("ExampleGpioPin", -1);`

Here the value -1 is a default value which is assigned to exampleGpioPin when a value for the key "ExampleGpioPin" is not present. A test should be done to ensure that a valid GPIO pin value has been assigned before using the value.
