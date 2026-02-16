# Welcome to the only_craft_once wiki!
The config file is generated when the game is first opened (if there's no file).
> [03:42:59] [modloading-worker-0/ERROR] [OnlyCraftOnce/]: Error while loading config:C:*********\only_craft_once\neoforge\run\config\only_craft_once.json
<img width="342" height="355" alt="Screenshot 2026-02-16 034539-2" src="https://github.com/user-attachments/assets/041efb87-0065-4b0b-976e-4309e5ae3372" />

***

The config is structured 
`[{id:String,max:int},{id:String,max:int},{id:String,max:int},{id:String,max:int}]`

id -> The id of the item, writen as \<modId>:\<itemName> ,
max -> the maximum amount of that item that can be crafted

***

Here's an example,

<img width="450" height="127" alt="Screenshot 2026-02-16 035130" src="https://github.com/user-attachments/assets/03efccf8-982d-4a06-a414-1e173f2c62d1" />

This is the default config, it only allows 3 maces to be crafted.