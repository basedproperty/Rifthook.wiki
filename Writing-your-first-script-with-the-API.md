# Writing your first script with the API

To get started, you must first get the API itself. To do that, simply use the "GetRifthookAPI" method on game.
```lua
local RifthookAPI = game:GetRifthookAPI()
```
If you print the contents of the API, you may notice some strings and tables, also known as "Services", which can carry out a lot of purposes. This is explained in the wiki. 

## Example Script

This script will print out the version of Rifthook used internally.

```lua
local RifthookAPI = game:GetRifthookAPI()
print(RifthookAPI.InternalVersion)
```