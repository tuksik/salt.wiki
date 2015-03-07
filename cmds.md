Nice start from http://www.xenuser.org/saltstack-cheat-sheet/
# Useful Salt commands
## Key-Management

Listing all Salt key registration requests

```sh salt-key -L```

Accepting all Salt key requests:
 
`salt-key -A`

Accepting a single Salt key request, where minion_id is the name of the Minion:
 
`salt-key -a minion_id`

Removing the key of a Salt Minion, where minion_id is the name of the Minion:

`salt-key -d minion_id`

## Daily sysadmin stuff
List available package updates for all Minions

```sh
salt "*" pkg.list_upgrades
```