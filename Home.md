# What is HWObfuskatorSkript

HWObfuskatorSkript: Code obfuscation tool for Skript. Protects code by making it hard to understand

HWObfuskatorSkript It's a tool used to obfuscate code. make elusive It was specifically designed to obfuscate code written in a language "Skript", a transcoding tool without changing its functionality. using only techniques such as code obfuscation Renaming variables and functions Adding unnecessary code structures and encryption or encryption ObfuskatorSkript Help protect sensitive or proprietary code from unauthorized access and intellectual property theft by making it difficult to understand and modify.

Inspired by: Wildfuskator

***

## How to Obfuscates a script
Obfuscates a script into another file that's loadable via the load hwobfuscate skript file is effect. Keep in mind that the power you obfuscate the file by will also be the one you need to input when you load that file.

<details><summary>Effect:</summary>

* `hwobfuscate skript file %string% to %string% with power %number%`

</details>

<details><summary>Example:</summary>

* `hwobfuscate skript file "plugins\Skript\scripts\hw.sk" to "plugins\Skript\scripts\hw_obf.sk" with power 20`

</details>

***

## How to Load a script Obfuscates 
Loads a file that was obfuscated with HWObfuskatorSkript as if it was a regular Skript file. The power number should be the same as when it was obfuscated.

<details><summary>Effect:</summary>

* `load hwobfuscate skript file is %string% by power %number%`

</details>

<details><summary>Example:</summary>

* `load hwobfuscate skript file is "plugins\Skript\scripts\hw_obf.sk" by power 20`

</details>

***

## Example a Skript to Use
<details><summary>welcome.sk</summary>

    on join:
        broadcast "Welcome %player% to Join Server!!"

</details>

<details><summary>obfuscate.sk</summary>

    #<text> is name file to use
    command /obfuscatefile [<text>]:
        trigger:
            hwobfuscate skript file "plugins\Skript\scripts\%arg-1%.sk" to "plugins\Skript\scripts\%arg-1%_obf.sk" with power 20

    command /obfuscateload [<text>]:
        trigger:
            load hwobfuscate skript file is "plugins\Skript\scripts\%arg-1%_obf.sk" by power 20

</details>

To obfuscate the `welcome.sk` file, use the `/obfuscatefile welcome` command. After that you will get a file. `welcome_obf.sk` came

If you want to load the file `welcome_obf.sk` Just use the command `/obfuscateload welcome`
