# Print the help
You can print the help with the command: 
```shell
./ansibash.sh --help
```
output: 
```shell
USAGE: ansibash.sh [OPTION] COMMAND
Run a command or a script on multiple targets.
OPTION:
-h, --hosts    List of hosts (separated by commas) where the command should be broadcast. 
-i, --inventory    Inventory file with one host per line
-u, --user     User used for connexion (ssh)
-o, --output   Print all result to a output file
-c, --command  Command to broadcast on hosts (always put at the end of the command)
-s, --script   Run a script to the remote target
--help         Print this help
```
