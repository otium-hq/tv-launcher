# TV Launcher 📺

![](https://img.shields.io/gitlab/pipeline-status/otium-hq/tv-launcher?branch=main&logo=gitlab)
![](https://gitlab.com/otium-hq/tv-launcher/badges/main/coverage.svg)
![](https://img.shields.io/badge/2.4.21-gray?logo=kotlin)
![](https://img.shields.io/badge/API_37-gray?logo=android)

## 📖 About

The home screen for the Pi 5 running LineageOS TV on the living room LG C5. Apps reach the home server by domain name. See the [system](../otium/readme.md).

## Diagrams

```plantuml
rectangle pi5_tv #line.dashed {
    rectangle tv_launcher
    collections apps
}
node lg_c5
rectangle home_server

tv_launcher -r- apps
pi5_tv -d- lg_c5: hdmi
apps -r- home_server: https
```
