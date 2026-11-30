# zimavi's beta Flatpak repository (moved)

This repository is no longer used. Both channels are now published from
[zimavi/flatpak](https://github.com/zimavi/flatpak).

The beta remote itself has not moved: an added remote keeps working and keeps getting updates. To add it:

```sh
flatpak remote-add --if-not-exists zimavi-beta https://flatpak.zimavi.net.ua/beta/zimavi.flatpakrepo
flatpak install zimavi-beta <app-id>//beta
```
