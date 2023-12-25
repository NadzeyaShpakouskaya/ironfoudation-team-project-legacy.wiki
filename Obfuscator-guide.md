There is an _obfuscator.sh_ script in the _scripts/obfuscator_ folder. The script is aimed to obfuscate passed as an argument string. The passed string converts to a string consisting of UInt8 numbers separated by a space. Each number represents a byte obtained by performing an XOR operation between the byte representation of the obfuscated string and the byte representation of the salt string.

SCRIPT USAGE:
`./obfuscator.sh <string_to_obfuscate>`

The entire sequence of actions looks like this:

- Add a file with name _salt_ into the folder with the _obfuscator.sh._
- Insert a salt string into that file (to get the salt string, ask a team member).
- Run the _obfuscator.sh_ script with the original API key as an argument (to get the API key, ask a team member). There are different keys for dev and prod servers.
- As a result, you will get a file _api-key_ with the obfuscated key in the same folder as the script.
