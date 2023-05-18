# Welcome to the HWObfuskatorSkript wiki!


***

## How to Obfuscates a script
### Obfuscates a script into another file that's loadable via the load hwobfuscate skript file is effect. Keep in mind that the power you obfuscate the file by will also be the one you need to input when you load that file.

* **Effect:**
`hwobfuscate skript file %string% to %string% with power %number%`

* **Example:**
`hwobfuscate skript file "plugins\Skript\scripts\hw.sk" to "plugins\Skript\scripts\hw_obf.sk" with power 20`


***

## How to Load a script Obfuscates 
### Loads a file that was obfuscated with HWObfuskatorSkript as if it was a regular Skript file. The power number should be the same as when it was obfuscated.

* **Effect:**
`load hwobfuscate skript file is %string% by power %number%`

* **Example:**
`load hwobfuscate skript file is "plugins\Skript\scripts\hw_obf.sk" by power 20`