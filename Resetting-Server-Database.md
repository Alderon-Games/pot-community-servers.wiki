<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>
> [!CAUTION]
> We have moved our documentation to a new location! Please visit [Database Management](https://hosting.pathoftitans.wiki/setup/delete-database) for the most up-to-date information for this page.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>

If you want to delete the database of saved character and downloaded mods on your server, follow this tutorial. Please make sure you keep a backup of these files in case you want to restore your saved characters/mods. To make a backup, simply copy these folders to a secure location elsewhere. If you want to restore these files, move the folders back into their correct locations.

**Important Note:** The server must be stopped while editing server files. You must save your edits and restart your server for any edits to take effect.

## 1. Delete DatabaseCache

Path: `/DatabaseCache`

Delete the `DatabaseCache` folder.

Deleting this folder will delete all player characters and character progress. We recommend deleting this folder between installing new mods and major changes.

We also suggest periodically backing up this folder to ensure you can rollback player saves if there are any issues you encounter on your server.

## 2. Delete SaveGames

Path: `/SaveGames`

Delete the `SaveGames` folder.

Deleting this folder will reset water quality, waystone cooldowns, and other map-specific saved content.

![https://camo.githubusercontent.com/a6b37bceeb1d6b01cd47ff50c3bda49b59c7d3786fb43c6b35e765ea948bfe99/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3633393432343530373830363734343630392f3834333834313337393835393136393238302f756e6b6e6f776e2e706e67](https://camo.githubusercontent.com/a6b37bceeb1d6b01cd47ff50c3bda49b59c7d3786fb43c6b35e765ea948bfe99/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3633393432343530373830363734343630392f3834333834313337393835393136393238302f756e6b6e6f776e2e706e67)