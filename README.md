# Awesome Home Assistant

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-home-assistant?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-837-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-home-assistant?color=blue)](https://github.com/abordage/awesome-home-assistant/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-613,976-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-home-assistant)](LICENSE)

**Automated. Curated. Ranked.**

Integrations, dashboards, themes, add-ons, ESPHome components, and tools for Home Assistant. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

<details>
<summary>Contents</summary>

- [Add-ons](#add-ons)
- [AppDaemon](#appdaemon)
  - [Lighting](#appdaemon--lighting)
  - [Other](#appdaemon--other)
- [Automations](#automations)
  - [Blueprints](#automations--blueprints)
  - [Runtimes](#automations--runtimes)
- [Clients](#clients)
- [Dashboards](#dashboards)
  - [Calendar](#dashboards--calendar)
  - [Cameras](#dashboards--cameras)
  - [Cards](#dashboards--cards)
  - [Charts](#dashboards--charts)
  - [Climate](#dashboards--climate)
  - [Covers](#dashboards--covers)
  - [Energy](#dashboards--energy)
  - [Icons](#dashboards--icons)
  - [Kiosk](#dashboards--kiosk)
  - [Layout](#dashboards--layout)
  - [Lighting](#dashboards--lighting)
  - [Maps](#dashboards--maps)
  - [Media](#dashboards--media)
  - [Remotes](#dashboards--remotes)
  - [Status](#dashboards--status)
  - [Strategies](#dashboards--strategies)
  - [Themes](#dashboards--themes)
  - [Vacuums](#dashboards--vacuums)
  - [Weather](#dashboards--weather)
- [ESPHome](#esphome)
  - [Appliances](#esphome--appliances)
  - [Bluetooth](#esphome--bluetooth)
  - [Components](#esphome--components)
  - [Energy](#esphome--energy)
  - [Environment](#esphome--environment)
  - [Light](#esphome--light)
  - [Network](#esphome--network)
  - [Security](#esphome--security)
  - [Sensors](#esphome--sensors)
- [Example configurations](#example-configurations)
- [Integrations](#integrations)
  - [3D Printers](#integrations--3d-printers)
  - [Air Conditioning](#integrations--air-conditioning)
  - [Air Quality](#integrations--air-quality)
  - [Appliances](#integrations--appliances)
  - [Battery](#integrations--battery)
  - [Bluetooth](#integrations--bluetooth)
  - [Bridges](#integrations--bridges)
  - [Calendar](#integrations--calendar)
  - [Cameras](#integrations--cameras)
  - [Cars](#integrations--cars)
  - [Chargers](#integrations--chargers)
  - [Climate](#integrations--climate)
  - [Covers](#integrations--covers)
  - [Energy](#integrations--energy)
  - [Finance](#integrations--finance)
  - [Fuel](#integrations--fuel)
  - [Health](#integrations--health)
  - [Heating](#integrations--heating)
  - [Lighting](#integrations--lighting)
  - [Mail](#integrations--mail)
  - [Media](#integrations--media)
  - [Network](#integrations--network)
  - [Other](#integrations--other)
  - [Pets](#integrations--pets)
  - [Presence](#integrations--presence)
  - [Security](#integrations--security)
  - [Servers](#integrations--servers)
  - [Solar](#integrations--solar)
  - [Tariffs](#integrations--tariffs)
  - [Transport](#integrations--transport)
  - [Vacuums](#integrations--vacuums)
  - [Waste](#integrations--waste)
  - [Water](#integrations--water)
  - [Weather](#integrations--weather)
- [Tools](#tools)
- [Voice](#voice)

</details>


## Add-ons

- Repository of extra add-ons from one maintainer [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) ☆`2,690`
- The official Apps repository for Home Assistant [home-assistant/apps](https://github.com/home-assistant/apps) ☆`2,294`
- Official Zigbee2MQTT Home Assistant add-on [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) ☆`2,057`
- Community app repository, added by default [hassio-addons/repository](https://github.com/hassio-addons/repository) ☆`1,731`
- Cloudflare tunnel for remote access, no open ports [homeassistant-apps/app-cloudflared](https://github.com/homeassistant-apps/app-cloudflared) ☆`1,604`
- Browser VS Code with Home Assistant completion [hassio-addons/app-vscode](https://github.com/hassio-addons/app-vscode) ☆`702`
- Wires devices, APIs, and services in a flow editor [hassio-addons/app-node-red](https://github.com/hassio-addons/app-node-red) ☆`663`
- VPN that joins devices without opening ports [hassio-addons/app-tailscale](https://github.com/hassio-addons/app-tailscale) ☆`585`
- DNS that blocks ads and trackers on the network [hassio-addons/app-adguard-home](https://github.com/hassio-addons/app-adguard-home) ☆`569`
- SSH server and a web terminal in the frontend [hassio-addons/app-ssh](https://github.com/hassio-addons/app-ssh) ☆`554`
- Stock, shopping lists, recipes, and chores [hassio-addons/app-grocy](https://github.com/hassio-addons/app-grocy) ☆`471`
- Manages a UniFi network in the browser [hassio-addons/app-unifi](https://github.com/hassio-addons/app-unifi) ☆`396`
- Sends AirPlay audio to Chromecast speakers [hassio-addons/app-aircast](https://github.com/hassio-addons/app-aircast) ☆`412`
- Camera monitor and recorder on top of motion [hassio-addons/app-motioneye](https://github.com/hassio-addons/app-motioneye) ☆`341`
- Queries, charts, and alerts on metrics [hassio-addons/app-grafana](https://github.com/hassio-addons/app-grafana) ☆`286`
- Plays Spotify on the host, as a Connect target [hassio-addons/app-spotify-connect](https://github.com/hassio-addons/app-spotify-connect) ☆`264`
- Manages Tasmota devices and updates their firmware [hassio-addons/app-tasmoadmin](https://github.com/hassio-addons/app-tasmoadmin) ☆`262`
- Music library for local and online tracks [music-assistant/home-assistant-addon](https://github.com/music-assistant/home-assistant-addon) ☆`224`
- InfluxDB 1.x database with Chronograf and Kapacitor [hassio-addons/app-influxdb](https://github.com/hassio-addons/app-influxdb) ☆`206`
- Organizes and streams video, music, and photos [hassio-addons/app-plex](https://github.com/hassio-addons/app-plex) ☆`197`
- System monitor in the browser, with export to InfluxDB [hassio-addons/app-glances](https://github.com/hassio-addons/app-glances) ☆`193`
- GPS tracking server with no cloud [hassio-addons/app-traccar](https://github.com/hassio-addons/app-traccar) ☆`160`
- Sends AirPlay audio to Sonos and UPnP players [hassio-addons/app-airsonos](https://github.com/hassio-addons/app-airsonos) ☆`123`
- Runs CrowdSec and a firewall bouncer [crowdsecurity/home-assistant-addons](https://github.com/crowdsecurity/home-assistant-addons) ☆`101`
- Notebooks with live code, equations, and charts [hassio-addons/app-jupyterlab](https://github.com/hassio-addons/app-jupyterlab) ☆`71`
- Onion address for remote access, plus a SOCKS proxy [hassio-addons/app-tor](https://github.com/hassio-addons/app-tor) ☆`63`
- Watches who played what on a Plex server [hassio-addons/app-tautulli](https://github.com/hassio-addons/app-tautulli) ☆`46`
## AppDaemon


<a id="appdaemon--lighting"></a>
**Lighting**

- Spotify mood lights, closed to new users [NiklasReiche/ad-spotify-mood-lights-sync](https://github.com/NiklasReiche/ad-spotify-mood-lights-sync) ☆`46`

<a id="appdaemon--other"></a>
**Other**

- Runs Python automation apps and a wall dashboard [AppDaemon/appdaemon](https://github.com/AppDaemon/appdaemon) ☆`969`
- NSPanel firmware styled like a dashboard [joBr99/nspanel-lovelace-ui](https://github.com/joBr99/nspanel-lovelace-ui) ☆`998`
- Maps buttons and remotes to lights and scenes [xaviml/controllerx](https://github.com/xaviml/controllerx) ☆`371`
- Gateway from a Qolsys IQ Panel to alarm entities [xaf/qolsysgw](https://github.com/xaf/qolsysgw) ☆`223`
- AppDaemon monitor of Israeli rocket and hazard alerts [idodov/RedAlert](https://github.com/idodov/RedAlert) ☆`62`
- Speaks the time and reminders on smart speakers [UbhiTS/ad-alexatalkingclock](https://github.com/UbhiTS/ad-alexatalkingclock) ☆`41`
## Automations


<a id="automations--blueprints"></a>
**Blueprints**

- Importable automation blueprints, maintained as a set [EPMatt/awesome-ha-blueprints](https://github.com/EPMatt/awesome-ha-blueprints) ☆`1,490`
- Window cover blueprint, with a trace analyzer [hvorragend/ha-blueprints](https://github.com/hvorragend/ha-blueprints) ☆`179`

<a id="automations--runtimes"></a>
**Runtimes**

- Python automations, with state bound to variables [custom-components/pyscript](https://github.com/custom-components/pyscript) ☆`1,205`
- Runs device actions on a schedule [nielsfaber/scheduler-component](https://github.com/nielsfaber/scheduler-component) ☆`938`
- Creates and updates entities from Node-RED [zachowj/hass-node-red](https://github.com/zachowj/hass-node-red) ☆`592`
## Clients

- Home Assistant Companion for Android [home-assistant/android](https://github.com/home-assistant/android) ☆`4,128`
- Android kiosk with voice, music, and a photo screen [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite) ☆`3,462`
- Home Assistant for Apple platforms [home-assistant/iOS](https://github.com/home-assistant/iOS) ☆`2,449`
- Touch panel kiosk for a Linux device [leukipp/touchkio](https://github.com/leukipp/touchkio) ☆`1,732`
- Controls entities from a Stream Deck and shows state [cgiesche/streamdeck-homeassistant](https://github.com/cgiesche/streamdeck-homeassistant) ☆`1,069`
- Android app: voice, Bluetooth proxy, and intercom [knoop7/Ava-Pro](https://github.com/knoop7/Ava-Pro) ☆`623`
- Turns an Android device into a voice-controlled display [msp1974/ViewAssist_Companion_App](https://github.com/msp1974/ViewAssist_Companion_App) ☆`560`
- Desktop widget for devices on Windows, macOS, and Linux [Robertg761/HA-Desktop-Widget](https://github.com/Robertg761/HA-Desktop-Widget) ☆`116`
## Dashboards


<a id="dashboards--calendar"></a>
**Calendar**

- Calendar card with four layouts and a visual editor [alexpfau/calendar-card-pro](https://github.com/alexpfau/calendar-card-pro) ☆`1,430`
- Calendar card with an event list and a month view [totaldebug/atomic-calendar-revive](https://github.com/totaldebug/atomic-calendar-revive) ☆`696`
- Week view of events from one or more calendars [FamousWolf/week-planner-card](https://github.com/FamousWolf/week-planner-card) ☆`529`
- Shows which trash is collected, from calendar events [idaho/hassio-trash-card](https://github.com/idaho/hassio-trash-card) ☆`392`
- Calendar card with month, week, and agenda views [superdingo101/daylight-calendar-card](https://github.com/superdingo101/daylight-calendar-card) ☆`309`

<a id="dashboards--cameras"></a>
**Cameras**

- Live camera view, with clips and snapshots [dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card) ☆`1,243`
- Camera glance card for the AArlo integration [twrecked/lovelace-hass-aarlo](https://github.com/twrecked/lovelace-hass-aarlo) ☆`76`

<a id="dashboards--cards"></a>
**Cards**

- Card collection you edit without writing YAML [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) ☆`5,334`
- Cards with pop-ups and a module store [Clooos/Bubble-Card](https://github.com/Clooos/Bubble-Card) ☆`4,806`
- Button for any entity, with its own actions [custom-cards/button-card](https://github.com/custom-cards/button-card) ☆`2,546`
- Fills cards with entities that match a filter [thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities) ☆`1,852`
- Edits device schedules for the scheduler component [nielsfaber/scheduler-card](https://github.com/nielsfaber/scheduler-card) ☆`1,298`
- Shows production, storage, and use in 2.5D [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) ☆`1,088`
- Sun position card, continued from the Sun Card [rejuvenate/lovelace-horizon-card](https://github.com/rejuvenate/lovelace-horizon-card) ☆`695`
- Swipes between dashboard views [zanna-37/hass-swipe-navigation](https://github.com/zanna-37/hass-swipe-navigation) ☆`593`
- Card config that can run JavaScript [iantrich/config-template-card](https://github.com/iantrich/config-template-card) ☆`577`
- Plant cards for readings and care tasks [Olen/lovelace-flower-card](https://github.com/Olen/lovelace-flower-card) ☆`529`
- Dynamically replace cards depending on occasion [thomasloven/lovelace-state-switch](https://github.com/thomasloven/lovelace-state-switch) ☆`478`
- Makes and receives SIP calls from the dashboard [TECH7Fox/sipcore-hass-integration](https://github.com/TECH7Fox/sipcore-hass-integration) ☆`340`
- Restricts actions on the cards placed inside [iantrich/restriction-card](https://github.com/iantrich/restriction-card) ☆`327`
- Uptime strip for binary sensors [dylandoamaral/uptime-card](https://github.com/dylandoamaral/uptime-card) ☆`342`
- States, attributes, and icons for several entities [marcokreeft87/room-card](https://github.com/marcokreeft87/room-card) ☆`322`
- Table card with flexible columns and rows [custom-cards/flex-table-card](https://github.com/custom-cards/flex-table-card) ☆`288`
- Reuses one card template across the dashboard [brunosabot/streamline-card](https://github.com/brunosabot/streamline-card) ☆`280`
- Shows Formula One data [marcokreeft87/formulaone-card](https://github.com/marcokreeft87/formulaone-card) ☆`256`
- Shows a direction on a compass dial [tomvanswam/compass-card](https://github.com/tomvanswam/compass-card) ☆`247`
- Hex menu of buttons that opens on a card [Sian-Lee-SA/honeycomb-menu](https://github.com/Sian-Lee-SA/honeycomb-menu) ☆`230`
- Shows the history of one or more entities [royto/logbook-card](https://github.com/royto/logbook-card) ☆`231`
- Controls an Alarmo panel, with the exit countdown [nielsfaber/alarmo-card](https://github.com/nielsfaber/alarmo-card) ☆`201`
- Adds templates and icon colors; core discourages it [Mariusthvdb/custom-ui](https://github.com/Mariusthvdb/custom-ui) ☆`166`
- Table built from a list inside an entity [iantrich/list-card](https://github.com/iantrich/list-card) ☆`155`
- Sensors, lights, and switches in a room [junalmeida/homeassistant-minimalistic-area-card](https://github.com/junalmeida/homeassistant-minimalistic-area-card) ☆`144`
- Adds style and theme options to existing cards [jcwillox/lovelace-canary](https://github.com/jcwillox/lovelace-canary) ☆`132`
- Live scores for tracked teams [vasqued2/ha-teamtracker-card](https://github.com/vasqued2/ha-teamtracker-card) ☆`146`
- Shows the air quality index and the weather [dnguyen800/air-visual-card](https://github.com/dnguyen800/air-visual-card) ☆`111`
- Plus and minus buttons for number entities [junkfix/numberbox-card](https://github.com/junkfix/numberbox-card) ☆`134`
- Searches entities and runs a matched action [postlund/search-card](https://github.com/postlund/search-card) ☆`129`
- Text divider as a row or a card [iantrich/text-divider-row](https://github.com/iantrich/text-divider-row) ☆`108`
- Slider for lights, covers, fans, and climate [nicufarmache/lovelace-big-slider-card](https://github.com/nicufarmache/lovelace-big-slider-card) ☆`105`
- Shows or hides a card [PiotrMachowski/Home-Assistant-Lovelace-Local-Conditional-card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-Local-Conditional-card) ☆`126`
- Fills a card background to a sensor level [swingerman/lovelace-fluid-level-background-card](https://github.com/swingerman/lovelace-fluid-level-background-card) ☆`88`
- Edits configuration YAML from the dashboard [junkfix/config-editor-card](https://github.com/junkfix/config-editor-card) ☆`103`
- Round menu of commands on a picture element [iantrich/radial-menu](https://github.com/iantrich/radial-menu) ☆`69`
- Sends a notification from the dashboard [bernikr/lovelace-notify-card](https://github.com/bernikr/lovelace-notify-card) ☆`64`
- Groups picture elements and toggles them [custom-cards/group-element](https://github.com/custom-cards/group-element) ☆`65`
- Picture that reloads from a URL or an entity [dimagoltsman/refreshable-picture-card](https://github.com/dimagoltsman/refreshable-picture-card) ☆`42`
- Lists package tracking numbers, as links [ljmerza/tracking-number-card](https://github.com/ljmerza/tracking-number-card) ☆`40`
- Controls a Xiaomi pedestal fan [fineemb/lovelace-fan-xiaomi](https://github.com/fineemb/lovelace-fan-xiaomi) ☆`41`
- Reusable card templates, synced across dashboards [daredoes/linked-lovelace-ui](https://github.com/daredoes/linked-lovelace-ui) ☆`34`
- Shows torrents and can start or stop them [amaximus/transmission-card](https://github.com/amaximus/transmission-card) ☆`42`
- Departure card for the RMV public transport service [custom-cards/rmv-card](https://github.com/custom-cards/rmv-card) ☆`29`
- Analog clock with a localized date [tomasrudh/analogclock](https://github.com/tomasrudh/analogclock) ☆`28`
- Days between a date and today [a-p-z/datetime-card](https://github.com/a-p-z/datetime-card) ☆`23`
- Controls a StarLine car alarm [Anonym-tsk/lovelace-starline-card](https://github.com/Anonym-tsk/lovelace-starline-card) ☆`38`
- Shows Switch games on sale from your wish list [custom-cards/nintendo-wishlist-card](https://github.com/custom-cards/nintendo-wishlist-card) ☆`16`
- Shows departures and delays from HASL sensors [hasl-sensor/lovelace-hasl-departure-card](https://github.com/hasl-sensor/lovelace-hasl-departure-card) ☆`24`
- Fullscreen, zoom, and screen lock [mathoudebine/homeassistant-browser-control-card](https://github.com/mathoudebine/homeassistant-browser-control-card) ☆`27`
- Companion card for the Irrigation Unlimited integration [rgc99/irrigation-unlimited-card](https://github.com/rgc99/irrigation-unlimited-card) ☆`23`
- Upcoming departures from a Budapest stop [amaximus/bkk-stop-card](https://github.com/amaximus/bkk-stop-card) ☆`17`

<a id="dashboards--charts"></a>
**Charts**

- Line graph and the current value of a sensor [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card) ☆`3,925`
- Charts entity history with ApexCharts on Lovelace [RomRider/apexcharts-card](https://github.com/RomRider/apexcharts-card) ☆`1,937`
- Plots interactive graphs [dbuezas/lovelace-plotly-graph-card](https://github.com/dbuezas/lovelace-plotly-graph-card) ☆`726`
- Sankey chart of flows between numeric entities [MindFreeze/ha-sankey-chart](https://github.com/MindFreeze/ha-sankey-chart) ☆`687`
- Progress bar for timers and timed devices [rianadon/timer-bar-card](https://github.com/rianadon/timer-bar-card) ☆`616`
- Gauge you lay out with text, icons, and history [AmoebeLabs/flex-horseshoe-card](https://github.com/AmoebeLabs/flex-horseshoe-card) ☆`403`
- Bar for a battery, a cycle, or a level [francois-le-ko4la/lovelace-entity-progress-card](https://github.com/francois-le-ko4la/lovelace-entity-progress-card) ☆`297`
- Gauge card with a needle, half circle, or pie [selvalt7/modern-circular-gauge](https://github.com/selvalt7/modern-circular-gauge) ☆`290`
- Sensor bars and gauges, also inside a tile [cdelaet/sensor-bar-card-plus](https://github.com/cdelaet/sensor-bar-card-plus) ☆`112`
- Australian rain radar that pans and zooms [Makin-Things/bom-radar-card](https://github.com/Makin-Things/bom-radar-card) ☆`122`
- Dutch rain forecast; the app replaces this card [aex351/home-assistant-neerslag-card](https://github.com/aex351/home-assistant-neerslag-card) ☆`38`

<a id="dashboards--climate"></a>
**Climate**

- Round thermostat dial that follows your theme [ciotlosm/lovelace-thermostat-dark-card](https://github.com/ciotlosm/lovelace-thermostat-dark-card) ☆`747`
- Climate card made for better_thermostat [KartoffelToby/better-thermostat-ui-card](https://github.com/KartoffelToby/better-thermostat-ui-card) ☆`394`
- Controls an air purifier; new features have stopped [denysdovhan/purifier-card](https://github.com/denysdovhan/purifier-card) ☆`346`
- Minimalistic climate card [artem-sedykh/mini-climate-card](https://github.com/artem-sedykh/mini-climate-card) ☆`326`
- Minimalistic humidifier card [artem-sedykh/mini-humidifier](https://github.com/artem-sedykh/mini-humidifier) ☆`163`
- Thermostat dial with the room temperature [fineemb/lovelace-thermostat-card](https://github.com/fineemb/lovelace-thermostat-card) ☆`127`

<a id="dashboards--covers"></a>
**Covers**

- Vertical slider for a cover position [konnectedvn/lovelace-vertical-slider-cover-card](https://github.com/konnectedvn/lovelace-vertical-slider-cover-card) ☆`57`
- Three preset positions for a cover [finity69x2/cover-position-preset-row](https://github.com/finity69x2/cover-position-preset-row) ☆`29`

<a id="dashboards--energy"></a>
**Energy**

- Power flow card, extended from the official one [flixlix/power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus) ☆`1,234`
- Animated power flow, styled like the inverter screen [slipx06/sunsynk-power-flow-card](https://github.com/slipx06/sunsynk-power-flow-card) ☆`411`
- Shows how power is distributed [JonahKr/power-distribution-card](https://github.com/JonahKr/power-distribution-card) ☆`243`
- Spain hourly electricity prices [danimart1991/pvpc-hourly-pricing-card](https://github.com/danimart1991/pvpc-hourly-pricing-card) ☆`112`
- Octopus Energy prices for each half hour [lozzd/octopus-energy-rates-card](https://github.com/lozzd/octopus-energy-rates-card) ☆`104`
- Voltage, current, power, and frequency [Sese-Schneider/ha-energy-overview-card](https://github.com/Sese-Schneider/ha-energy-overview-card) ☆`63`
- Linky card for the MyElectricalData sensors [MyElectricalData/content-card-linky](https://github.com/MyElectricalData/content-card-linky) ☆`29`

<a id="dashboards--icons"></a>
**Icons**

- Brand icons you call with the phu: prefix [elax46/custom-brand-icons](https://github.com/elax46/custom-brand-icons) ☆`1,137`
- Deprecated. Use hass-custom_icons instead [thomasloven/hass-fontawesome](https://github.com/thomasloven/hass-fontawesome) ☆`347`
- SF Symbols icons, more than 3000 of them [menahishayan/HomeAssistant-Cupertino-Icons](https://github.com/menahishayan/HomeAssistant-Cupertino-Icons) ☆`230`
- Additional icons to accompany the MDI icons [hulkhaugen/hass-bha-icons](https://github.com/hulkhaugen/hass-bha-icons) ☆`181`
- Icons for Yandex devices [iswitch/ha-yandex-icons](https://github.com/iswitch/ha-yandex-icons) ☆`81`

<a id="dashboards--kiosk"></a>
**Kiosk**

- Wall panel mode with a photo and video screensaver [j-a-n/lovelace-wallpanel](https://github.com/j-a-n/lovelace-wallpanel) ☆`899`
- Hides the Home Assistant header and/or sidebar [NemesisRE/kiosk-mode](https://github.com/NemesisRE/kiosk-mode) ☆`859`

<a id="dashboards--layout"></a>
**Layout**

- Applies CSS to cards and other frontend parts [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) ☆`1,881`
- Controls how cards are placed on a view [thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card) ☆`1,269`
- Groups several cards into one card [ofekashery/vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card) ☆`990`
- Clock and weather in an iOS style, with animation [pkissling/clock-weather-card](https://github.com/pkissling/clock-weather-card) ☆`942`
- Bottom bar on a phone, side bar on a desktop [joseluis9595/lovelace-navbar-card](https://github.com/joseluis9595/lovelace-navbar-card) ☆`899`
- Hides extra rows inside an entities card [thomasloven/lovelace-fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row) ☆`708`
- Adds a configurable sidebar to every dashboard page [DBuit/sidebar-card](https://github.com/DBuit/sidebar-card) ☆`502`
- Hides other cards until you expand it [Alia5/lovelace-expander-card](https://github.com/Alia5/lovelace-expander-card) ☆`423`
- Per-user sidebar for dashboards [elchininet/custom-sidebar](https://github.com/elchininet/custom-sidebar) ☆`311`
- Puts groups of cards on separate tabs [kinghat/tabbed-card](https://github.com/kinghat/tabbed-card) ☆`191`
- Redirects a dashboard view based on entity state [ben8p/lovelace-tab-redirect-card](https://github.com/ben8p/lovelace-tab-redirect-card) ☆`28`

<a id="dashboards--lighting"></a>
**Lighting**

- Controls an RGB light [bokub/rgb-light-card](https://github.com/bokub/rgb-light-card) ☆`581`
- Light controls laid out like the Hue app [Gh61/lovelace-hue-like-light-card](https://github.com/Gh61/lovelace-hue-like-light-card) ☆`396`
- Controls a light or switch, with a color wheel [ljmerza/light-entity-card](https://github.com/ljmerza/light-entity-card) ☆`289`
- Three brightness presets for dimmable lights [finity69x2/light-brightness-preset-row](https://github.com/finity69x2/light-brightness-preset-row) ☆`37`

<a id="dashboards--maps"></a>
**Maps**

- Controls map-based robot vacuums [PiotrMachowski/lovelace-xiaomi-vacuum-map-card](https://github.com/PiotrMachowski/lovelace-xiaomi-vacuum-map-card) ☆`1,968`
- 3D floor plan you draw and control [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) ☆`1,457`
- Floorplan card with a drag-and-drop editor [irori-org/easy-floorplan](https://github.com/irori-org/easy-floorplan) ☆`721`
- Draws the Zigbee2MQTT network map [azuwis/zigbee2mqtt-networkmap](https://github.com/azuwis/zigbee2mqtt-networkmap) ☆`341`
- Floor plan panel for lights, locks, and room presence [gbroeckling/padspanHA](https://github.com/gbroeckling/padspanHA) ☆`313`
- Map of entities, with history and extra layers [nathan-gs/ha-map-card](https://github.com/nathan-gs/ha-map-card) ☆`145`
- Amap map card, a remake of the official map card [fineemb/lovelace-cn-map-card](https://github.com/fineemb/lovelace-cn-map-card) ☆`52`
- Live 3D floor plan drawn over a plan photo, or by AI [Alex-2t/home-twin](https://github.com/Alex-2t/home-twin) ☆`41`

<a id="dashboards--media"></a>
**Media**

- Minimalistic media card for Home Assistant Lovelace UI [kalkih/mini-media-player](https://github.com/kalkih/mini-media-player) ☆`1,739`
- Controls Sonos players, the queue, and a sleep timer [punxaphil/custom-sonos-card](https://github.com/punxaphil/custom-sonos-card) ☆`334`
- Launches a Plex movie or show on the TV [JurajNyiri/PlexMeetsHomeAssistant](https://github.com/JurajNyiri/PlexMeetsHomeAssistant) ☆`155`

<a id="dashboards--remotes"></a>
**Remotes**

- Remotes drawn to look like the physical ones [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote) ☆`1,129`
- Universal remote for TVs and media players [Nerwyn/universal-remote-card](https://github.com/Nerwyn/universal-remote-card) ☆`649`
- Remote Control for LG TV WebOS [madmicio/LG-WebOS-Remote-Control](https://github.com/madmicio/LG-WebOS-Remote-Control) ☆`606`
- Sends IR commands from an on-screen remote [dimagoltsman/generic-remote-control-card](https://github.com/dimagoltsman/generic-remote-control-card) ☆`104`
- Touchpad remote for controlling a Samsung TV [iablon/HomeAssistant-Touchpad-Card](https://github.com/iablon/HomeAssistant-Touchpad-Card) ☆`23`

<a id="dashboards--status"></a>
**Status**

- Shows the battery level of devices [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) ☆`1,300`
- States, attributes, and icons on one entity row [benct/lovelace-multiple-entity-row](https://github.com/benct/lovelace-multiple-entity-row) ☆`960`
- Slider on a row of an entities card [thomasloven/lovelace-slider-entity-row](https://github.com/thomasloven/lovelace-slider-entity-row) ☆`929`
- Buttons, sliders, and inputs that run actions [Nerwyn/custom-card-features](https://github.com/Nerwyn/custom-card-features) ☆`457`
- Buttons with tap, double-tap, and hold actions [jcwillox/lovelace-paper-buttons-row](https://github.com/jcwillox/lovelace-paper-buttons-row) ☆`370`
- Vehicle range, status, and a small map [ngocjohn/vehicle-status-card](https://github.com/ngocjohn/vehicle-status-card) ☆`319`
- Slider and button cards [AnthonMS/my-cards](https://github.com/AnthonMS/my-cards) ☆`177`
- Button card with an integrated entity slider [custom-cards/slider-button-card](https://github.com/custom-cards/slider-button-card) ☆`145`
- Neumorphic card with templated text [Savjee/button-text-card](https://github.com/Savjee/button-text-card) ☆`131`
- Collects OpenSprinkler status on one card [rianadon/opensprinkler-card](https://github.com/rianadon/opensprinkler-card) ☆`89`
- Two or three preset speeds for a fan [finity69x2/fan-percent-button-row](https://github.com/finity69x2/fan-percent-button-row) ☆`40`
- Shows the GitHub stats you choose [maxwroc/github-flexi-card](https://github.com/maxwroc/github-flexi-card) ☆`33`
- On and off buttons for any binary entity [finity69x2/binary-control-button-row](https://github.com/finity69x2/binary-control-button-row) ☆`26`
- Two or three preset modes for a fan [finity69x2/fan-mode-button-row](https://github.com/finity69x2/fan-mode-button-row) ☆`18`

<a id="dashboards--strategies"></a>
**Strategies**

- Custom dashboard, now continued in a fork [matt8707/ha-fusion](https://github.com/matt8707/ha-fusion) ☆`3,027`
- Theme of cards and chips [UI-Lovelace-Minimalist/UI](https://github.com/UI-Lovelace-Minimalist/UI) ☆`2,107`
- Auto-built dashboard; new work is elsewhere [dwainscheeren/dwains-lovelace-dashboard](https://github.com/dwainscheeren/dwains-lovelace-dashboard) ☆`2,093`
- Control devices by mapping them onto an SVG [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) ☆`1,678`
- Personal mobile-first dashboard, shared as-is [Clooos/Home-Assistant-Mobile-First](https://github.com/Clooos/Home-Assistant-Mobile-First) ☆`1,398`
- Generates a Mushroom dashboard for your areas [DigiLive/mushroom-strategy](https://github.com/DigiLive/mushroom-strategy) ☆`676`
- Builds views from areas, entities, and states [TheRealSimon42/simon42-dashboard-strategy](https://github.com/TheRealSimon42/simon42-dashboard-strategy) ☆`320`
- Builds a dashboard from your rooms and devices [willsanderson/Hemma](https://github.com/willsanderson/Hemma) ☆`322`

<a id="dashboards--themes"></a>
**Themes**

- Frosted glass theme in light or dark [wessamlauf/homeassistant-frosted-glass-themes](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) ☆`1,115`
- Themes inspired by iOS Dark and Light Mode [basnijholt/lovelace-ios-themes](https://github.com/basnijholt/lovelace-ios-themes) ☆`894`
- Star Trek LCARS theme [th3jesta/ha-lcars](https://github.com/th3jesta/ha-lcars) ☆`625`
- Theme and cards in light and dark palettes [acosta290/fluvy](https://github.com/acosta290/fluvy) ☆`574`
- Soothing pastel theme for Home Assistant [catppuccin/home-assistant](https://github.com/catppuccin/home-assistant) ☆`522`
- Material Design 3 Theme for Home Assistant [Nerwyn/material-you-theme](https://github.com/Nerwyn/material-you-theme) ☆`496`
- Dark, light, and e-ink theme [TilmanGriesel/graphite](https://github.com/TilmanGriesel/graphite) ☆`483`
- Liquid Glass theme for iOS and visionOS [Nezz/homeassistant-visionos-theme](https://github.com/Nezz/homeassistant-visionos-theme) ☆`460`
- Dark Blue Theme for Home Assistant [aFFekopp/noctis](https://github.com/aFFekopp/noctis) ☆`314`
- Only the square and shadow Mushroom themes [piitaya/lovelace-mushroom-themes](https://github.com/piitaya/lovelace-mushroom-themes) ☆`315`
- A Dark Theme for Home Assistant [seangreen2/slate_theme](https://github.com/seangreen2/slate_theme) ☆`142`
- Dark theme inspired by the film Your Name [Nihvel/your_name](https://github.com/Nihvel/your_name) ☆`61`
- Cyberpunk 2077 interface theme [flejz/hass-cyberpunk-2077-theme](https://github.com/flejz/hass-cyberpunk-2077-theme) ☆`73`
- Midnight theme for Home Assistant [home-assistant-community-themes/midnight](https://github.com/home-assistant-community-themes/midnight) ☆`55`
- Nordic light and dark themes, with blue variants [coltondick/nordic-theme-main](https://github.com/coltondick/nordic-theme-main) ☆`46`
- Animated icons for default Home Assistant weather card [wowgamr/animated-weather-card](https://github.com/wowgamr/animated-weather-card) ☆`30`
- Transparent blue theme [JOHLC/transparentblue](https://github.com/JOHLC/transparentblue) ☆`33`
- Light and dark theme in WhatsApp colors [robinwittebol/whatsapp-theme](https://github.com/robinwittebol/whatsapp-theme) ☆`18`

<a id="dashboards--vacuums"></a>
**Vacuums**

- Shows and controls a robot vacuum [denysdovhan/vacuum-card](https://github.com/denysdovhan/vacuum-card) ☆`1,281`

<a id="dashboards--weather"></a>
**Weather**

- Animated rain radar from RainViewer, NOAA, and DWD [jpettitt/weather-radar-card](https://github.com/jpettitt/weather-radar-card) ☆`485`
- Upcoming weather as a colored hourly bar [decompil3d/lovelace-hourly-weather](https://github.com/decompil3d/lovelace-hourly-weather) ☆`410`
- Weather, forecast, marine data, and alerts [r-renato/ha-card-weather-conditions](https://github.com/r-renato/ha-card-weather-conditions) ☆`301`
- Meteoalarm, Meteo-France and DWD severe weather warnings [MrBartusek/MeteoalarmCard](https://github.com/MrBartusek/MeteoalarmCard) ☆`170`
- 15-day ColorfulClouds weather forecast [fineemb/lovelace-colorfulclouds-weather-card](https://github.com/fineemb/lovelace-colorfulclouds-weather-card) ☆`122`
- Meteo-France forecast, rain, and alerts [hacf-fr/lovelace-meteofrance-weather-card](https://github.com/hacf-fr/lovelace-meteofrance-weather-card) ☆`92`
- Astrophotography conditions from AstroWeather [mawinkler/astroweather-card](https://github.com/mawinkler/astroweather-card) ☆`40`
## ESPHome


<a id="esphome--appliances"></a>
**Appliances**

- Philips 2200 and 3200 coffee machines [TillFleisch/ESPHome-Philips-Smart-Coffee](https://github.com/TillFleisch/ESPHome-Philips-Smart-Coffee) ☆`317`
- Reads iGrill and Pulse BBQ thermometer values [bendikwa/esphome-igrill](https://github.com/bendikwa/esphome-igrill) ☆`76`

<a id="esphome--bluetooth"></a>
**Bluetooth**

- Controls a Tesla over Bluetooth, on an ESP32 [yoziru/esphome-tesla-ble](https://github.com/yoziru/esphome-tesla-ble) ☆`381`
- Tested devices that proxy Bluetooth [esphome/bluetooth-proxies](https://github.com/esphome/bluetooth-proxies) ☆`375`
- Controls lamps and fans over BLE advertising [aronsky/esphome-components](https://github.com/aronsky/esphome-components) ☆`101`
- ESPHome configs, including AirTag-style trackers [barrenechea/esphome-config-files](https://github.com/barrenechea/esphome-config-files) ☆`18`

<a id="esphome--components"></a>
**Components**

- Controls ESP32, ESP8266, BK72xx, and RP2040 from config files [esphome/esphome](https://github.com/esphome/esphome) ☆`12,316`
- Personal ESPHome components, some now upstream [ssieb/esphome_components](https://github.com/ssieb/esphome_components) ☆`253`
- ESPHome components for MIoT devices [dhewg/esphome-miot](https://github.com/dhewg/esphome-miot) ☆`245`
- Trinamic stepper drivers for ESPHome [slimcdk/esphome-custom-components](https://github.com/slimcdk/esphome-custom-components) ☆`76`

<a id="esphome--energy"></a>
**Energy**

- ESPHome component to monitor and control a Jikong Battery [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) ☆`1,079`
- Local Emporia Vue readings, every 5 seconds [emporia-vue-local/esphome](https://github.com/emporia-vue-local/esphome) ☆`825`
- Reads Victron devices over the VE.Direct port [KinDR007/VictronMPPT-ESPHOME](https://github.com/KinDR007/VictronMPPT-ESPHOME) ☆`420`
- ESPHome components for wireless M-Bus meter reading [SzczepanLeon/esphome-components](https://github.com/SzczepanLeon/esphome-components) ☆`362`
- Victron sensor data from Bluetooth ads [Fabian-Schmidt/esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble) ☆`419`
- Reads Swedish electricity meters over the P1 port [psvanstrom/esphome-p1reader](https://github.com/psvanstrom/esphome-p1reader) ☆`347`
- Monitors and controls a JBD BMS over UART or BLE [syssi/esphome-jbd-bms](https://github.com/syssi/esphome-jbd-bms) ☆`273`
- ESPHome component to monitor and control a pipsolar inverter [syssi/esphome-pipsolar](https://github.com/syssi/esphome-pipsolar) ☆`162`
- Monitors an APC or CyberPower UPS over USB [bullshit/esphome-components](https://github.com/bullshit/esphome-components) ☆`109`
- Reads DLMS/COSEM electricity meters [latonita/esphome-dlms-cosem](https://github.com/latonita/esphome-dlms-cosem) ☆`45`

<a id="esphome--environment"></a>
**Environment**

- Local control for Panasonic air conditioners [DomiStyle/esphome-panasonic-ac](https://github.com/DomiStyle/esphome-panasonic-ac) ☆`421`
- Controls Rheem heaters and HVAC without the cloud [esphome-econet/esphome-econet](https://github.com/esphome-econet/esphome-econet) ☆`390`
- ESPHome component for AUX air conditioners [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component) ☆`384`
- Controls Samsung HVAC units over the bus [omerfaruk-aran/esphome_samsung_hvac_bus](https://github.com/omerfaruk-aran/esphome_samsung_hvac_bus) ☆`337`
- Wired controller for LG HVAC units using ESPHome [JanM321/esphome-lg-controller](https://github.com/JanM321/esphome-lg-controller) ☆`306`
- Controls an Ecodan heat pump over CN105 [gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp) ☆`243`
- Esphome components for nibe heat pumps [elupus/esphome-nibe](https://github.com/elupus/esphome-nibe) ☆`130`
- Local control for Panasonic fresh-air units [ShadowZZP/esphome-panasonic-erv](https://github.com/ShadowZZP/esphome-panasonic-erv) ☆`26`

<a id="esphome--light"></a>
**Light**

- ESPHome integration for the Xiaomi Mijia Bedside Lamp [mmakaay/esphome-xiaomi_bslamp2](https://github.com/mmakaay/esphome-xiaomi_bslamp2) ☆`314`
- Firmware for Yeelight ceiling lights [syssi/esphome-yeelight-ceiling-light](https://github.com/syssi/esphome-yeelight-ceiling-light) ☆`245`
- Controls DMX512 devices over UART and RS485 [andyboeh/esphome-dmx512](https://github.com/andyboeh/esphome-dmx512) ☆`76`

<a id="esphome--network"></a>
**Network**

- HomeKit support for ESPHome on an ESP32 [rednblkx/HAP-ESPHome](https://github.com/rednblkx/HAP-ESPHome) ☆`342`
- SIP phone system for Home Assistant and ESP32 [n-IA-hane/esphome-intercom](https://github.com/n-IA-hane/esphome-intercom) ☆`326`
- ESPHome UART-over-TCP components and transparent UART [nebulous/esphome-uart-link](https://github.com/nebulous/esphome-uart-link) ☆`31`
- Stratum-1 NTP server timed by GPS and PPS [tiehfood/esphome-gps-pps-ntp-server](https://github.com/tiehfood/esphome-gps-pps-ntp-server) ☆`21`

<a id="esphome--security"></a>
**Security**

- Controls a garage door opener over Wi-Fi [ratgdo/esphome-ratgdo](https://github.com/ratgdo/esphome-ratgdo) ☆`579`
- ESPHome firmware for Konnected alarm hardware [konnected-io/konnected-esphome](https://github.com/konnected-io/konnected-esphome) ☆`146`
- ESPHome lock platform for Nuki Smartlock [uriyacovy/ESPHome_nuki_lock](https://github.com/uriyacovy/ESPHome_nuki_lock) ☆`132`
- Vista and DSC alarm panels, a web keypad, and Telegram [Dilbert66/esphome-components](https://github.com/Dilbert66/esphome-components) ☆`26`

<a id="esphome--sensors"></a>
**Sensors**

- Wi-Fi motion sensing for ESP32 [francescopace/espectre](https://github.com/francescopace/espectre) ☆`10,011`
## Example configurations

- Live Bear Stone Smart Home configuration to browse [CCOSTAN/Home-AssistantConfig](https://github.com/CCOSTAN/Home-AssistantConfig) ☆`5,350`
- Modular config tested nightly on stable, beta, and dev [frenck/home-assistant-config](https://github.com/frenck/home-assistant-config) ☆`2,046`
- Personal config built around presence detection [arsaboo/homeassistant-config](https://github.com/arsaboo/homeassistant-config) ☆`1,963`
- Personal config with documented automations [basnijholt/home-assistant-config](https://github.com/basnijholt/home-assistant-config) ☆`1,981`
- Personal config with 500+ automations [geekofweek/homeassistant](https://github.com/geekofweek/homeassistant) ☆`1,493`
- Live config with a floor plan of the house [DubhAd/Home-AssistantConfig](https://github.com/DubhAd/Home-AssistantConfig) ☆`692`
- Setup for a 25 m2 student room [klaasnicolaas/Student-homeassistant-config](https://github.com/klaasnicolaas/Student-homeassistant-config) ☆`222`
- Phone-first dashboard, edited in the UI [journaldethomas/home-assistant-config](https://github.com/journaldethomas/home-assistant-config) ☆`91`
- Kaoru Home dashboard in Lit, for a wall tablet [KaoruKanon/homeassistant-config](https://github.com/KaoruKanon/homeassistant-config) ☆`69`
## Integrations


<a id="integrations--3d-printers"></a>
**3D Printers**

- Bambu Lab printers via the cloud or LAN [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) ☆`2,547`
- UltiMaker 3, S3, S5, S7, and S8 printers [jellespijker/home-assistant-ultimaker](https://github.com/jellespijker/home-assistant-ultimaker) ☆`24`
- Controls Anycubic Mono X and Mono SE printers [adamoutler/anycubic-homeassistant](https://github.com/adamoutler/anycubic-homeassistant) ☆`18`

<a id="integrations--air-conditioning"></a>
**Air Conditioning**

- Controls Gree-protocol air conditioners on the LAN or cloud [hass-gree/gree-climate](https://github.com/hass-gree/gree-climate) ☆`542`
- Local Midea ACs and dehumidifiers [nbogojevic/homeassistant-midea-air-appliances-lan](https://github.com/nbogojevic/homeassistant-midea-air-appliances-lan) ☆`493`
- Controls Aqara and Xiaomi AC companion units [syssi/xiaomi_airconditioningcompanion](https://github.com/syssi/xiaomi_airconditioningcompanion) ☆`409`
- Comfort Cloud air conditioners, heat pumps, and tanks [sockless-coding/panasonic_cc](https://github.com/sockless-coding/panasonic_cc) ☆`284`
- Controls Winix purifiers, dehumidifiers, and air conditioners [iprak/winix](https://github.com/iprak/winix) ☆`214`
- Toshiba air conditioners over Wi-Fi [h4de5/home-assistant-toshiba_ac](https://github.com/h4de5/home-assistant-toshiba_ac) ☆`211`
- Mitsubishi mini-splits through Kumo Cloud [dlarrick/hass-kumo](https://github.com/dlarrick/hass-kumo) ☆`144`
- Controls Samsung ACs locally or through SmartThings [atxbyea/samsungrac](https://github.com/atxbyea/samsungrac) ☆`69`
- Controls Argo air conditioners on the local network [nyffchanium/argoclima-integration](https://github.com/nyffchanium/argoclima-integration) ☆`32`
- Controls Electra Smart air conditioners [yonatanp/electrasmart-custom-component](https://github.com/yonatanp/electrasmart-custom-component) ☆`32`
- Controls an IR air conditioner via a Harmony Hub [nickneos/HA_harmony_climate_component](https://github.com/nickneos/HA_harmony_climate_component) ☆`30`
- Extra swing positions for the built-in Gree [mullerdavid/hass_GreeExt](https://github.com/mullerdavid/hass_GreeExt) ☆`20`
- Controls an AC via a Xiaomi IR remote [Anonym-tsk/homeassistant-climate-xiaomi-remote](https://github.com/Anonym-tsk/homeassistant-climate-xiaomi-remote) ☆`32`

<a id="integrations--air-quality"></a>
**Air Quality**

- Adds German DWD pollen forecasts for today and tomorrow [mampfes/hacs_dwd_pollenflug](https://github.com/mampfes/hacs_dwd_pollenflug) ☆`150`
- Calculates an IAQ UK air-quality index from room sensors [Limych/ha-iaquk](https://github.com/Limych/ha-iaquk) ☆`129`
- Reads a local Luftdaten air sensor, no cloud [lichtteil/local_luftdaten](https://github.com/lichtteil/local_luftdaten) ☆`56`
- Reports the dominant pollen level in Hungary [amaximus/pollen_hu](https://github.com/amaximus/pollen_hu) ☆`18`

<a id="integrations--appliances"></a>
**Appliances**

- Controls Midea M-Smart appliances over the LAN [wuwentao/midea_ac_lan](https://github.com/wuwentao/midea_ac_lan) ☆`1,982`
- Controls Samsung appliances over the LAN, with no cloud [mbillow/localthings](https://github.com/mbillow/localthings) ☆`1,902`
- Detects cycles, names the program, and estimates time left [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) ☆`1,574`
- LG ThinQ air, laundry, and kitchen devices [ollo69/ha-smartthinq-sensors](https://github.com/ollo69/ha-smartthinq-sensors) ☆`1,334`
- Connects Haier smart-home devices [banto6/haier](https://github.com/banto6/haier) ☆`1,284`
- Controls Bosch, Siemens, Neff, and Constructa programs [ekutner/home-connect-hass](https://github.com/ekutner/home-connect-hass) ☆`1,050`
- Bosch and Siemens appliances over the LAN [chris-mc1/homeconnect_local_hass](https://github.com/chris-mc1/homeconnect_local_hass) ☆`564`
- Philips purifiers and humidifiers over local CoAP [kongo09/philips-airpurifier-coap](https://github.com/kongo09/philips-airpurifier-coap) ☆`395`
- Haier, Candy, and Hoover appliances in the hOn app [gvigroux/hon](https://github.com/gvigroux/hon) ☆`301`
- Beko, Grundig, Bauknecht, and Arcelik [home-assistant-HomeWhiz/home-assistant-HomeWhiz](https://github.com/home-assistant-HomeWhiz/home-assistant-HomeWhiz) ☆`167`
- Controls a Xiaomi rice cooker and pressure cooker [syssi/xiaomi_cooker](https://github.com/syssi/xiaomi_cooker) ☆`158`
- Candy and Haier laundry and ovens over the LAN [ofalvai/home-assistant-candy](https://github.com/ofalvai/home-assistant-candy) ☆`172`
- Miele cloud status via the gateway or Wi-Fi [HomeAssistant-Mods/home-assistant-miele](https://github.com/HomeAssistant-Mods/home-assistant-miele) ☆`168`
- Blueair purifiers, humidifiers, and fans [dahlb/ha_blueair](https://github.com/dahlb/ha_blueair) ☆`136`
- Redmond SkyKettle smart kettles [ClusterM/skykettle-ha](https://github.com/ClusterM/skykettle-ha) ☆`135`
- Reads and controls Electrolux and AEG Wellbeing devices [JohNan/homeassistant-wellbeing](https://github.com/JohNan/homeassistant-wellbeing) ☆`114`
- Monitoring and controlling Coway Airmega Purifiers [RobertD502/home-assistant-iocare](https://github.com/RobertD502/home-assistant-iocare) ☆`80`

<a id="integrations--battery"></a>
**Battery**

- Tracks battery type, last replacement, and low level [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) ☆`1,247`
- Monitors BLE battery management systems [patman15/BMS_BLE-HA](https://github.com/patman15/BMS_BLE-HA) ☆`389`
- Computes battery charge and discharge from its level [jugla/battery_consumption](https://github.com/jugla/battery_consumption) ☆`18`

<a id="integrations--bluetooth"></a>
**Bluetooth**

- Xiaomi devices over Wi-Fi, BLE, and Zigbee [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) ☆`6,313`
- Local control for Xiaomi and Aqara gateways [AlexxIT/XiaomiGateway3](https://github.com/AlexxIT/XiaomiGateway3) ☆`2,822`
- BLE monitor for passive BLE sensors [custom-components/ble_monitor](https://github.com/custom-components/ble_monitor) ☆`2,259`
- Reads tire pressure, temperature, and battery over BLE [bkbilly/tpms_ble](https://github.com/bkbilly/tpms_ble) ☆`87`
- Controls a Yeelight bedside lamp over Bluetooth [hcoohb/hass-yeelightbt](https://github.com/hcoohb/hass-yeelightbt) ☆`54`
- Reads RuuviTag temperature, humidity, pressure, and motion [ruuvi-friends/ruuvi-hass.io](https://github.com/ruuvi-friends/ruuvi-hass.io) ☆`41`

<a id="integrations--bridges"></a>
**Bridges**

- Local firmware for ESP8266 and ESP32 devices [arendst/Tasmota](https://github.com/arendst/Tasmota) ☆`25,089`
- Bridges Zigbee devices to MQTT, with no vendor hub [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) ☆`15,941`
- MQTT gateway for 433MHz, IR, and BLE [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) ☆`4,139`
- Controls climate, media players, fans, and lights over infrared [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) ☆`2,888`
- Milight gateway replacement for an ESP8266 or ESP32 [sidoh/esp8266_milight_hub](https://github.com/sidoh/esp8266_milight_hub) ☆`1,052`
- Zigbee devices on a modified Aqara gateway [niceboygithub/AqaraGateway](https://github.com/niceboygithub/AqaraGateway) ☆`654`
- Adds MQTT discovery for Shelly devices, not Plus or Pro [bieniu/ha-shellies-discovery](https://github.com/bieniu/ha-shellies-discovery) ☆`333`
- Local Bosch Smart Home Controller, no cloud [tschamm/boschshc-hass](https://github.com/tschamm/boschshc-hass) ☆`243`
- Hubitat devices through the Maker API [jason0x43/hacs-hubitat](https://github.com/jason0x43/hacs-hubitat) ☆`238`
- Adds MQTT discovery for Shelly Gen2, Gen3, and Gen4 [bieniu/ha-shellies-discovery-gen2](https://github.com/bieniu/ha-shellies-discovery-gen2) ☆`192`
- Niko Home Control II lights, switches, and climate [joleys/niko-home-control-II](https://github.com/joleys/niko-home-control-II) ☆`113`
- Rademacher covers and lights on a HomePilot [peribeir/homeassistant-rademacher](https://github.com/peribeir/homeassistant-rademacher) ☆`88`
- Vimar By-me lights, climate, covers, and audio [h4de5/home-assistant-vimar](https://github.com/h4de5/home-assistant-vimar) ☆`51`
- Local Salus iT600 devices on a UGE600 gateway [epoplavskis/homeassistant_salus](https://github.com/epoplavskis/homeassistant_salus) ☆`72`
- GCE IPX800 v4 inputs, outputs, and extensions [Aohzan/ipx800](https://github.com/Aohzan/ipx800) ☆`27`
- GCE IPX800 v5 inputs, outputs, and extensions [Aohzan/ipx800v5](https://github.com/Aohzan/ipx800v5) ☆`23`
- Local TapHome lights, climate, and covers [martindybal/taphome-homeassistant](https://github.com/martindybal/taphome-homeassistant) ☆`17`
- Dobiss NXT lights, switches, and covers [kesteraernoudt/dobiss](https://github.com/kesteraernoudt/dobiss) ☆`17`
- Eaton xComfort devices on one SHC zone [plamish/xcomfort](https://github.com/plamish/xcomfort) ☆`26`
- Brennenstuhl and Intertechno devices [tefinger/hass-brematic](https://github.com/tefinger/hass-brematic) ☆`20`
- Publishes MQTT discovery along with the state stream [koying/mqtt_discoverystream_ha](https://github.com/koying/mqtt_discoverystream_ha) ☆`19`

<a id="integrations--calendar"></a>
**Calendar**

- Calendar events from an ICS feed, not CalDAV [franc6/ics_calendar](https://github.com/franc6/ics_calendar) ☆`202`
- Anniversary Countdown Sensor for Home Assistant [pinkywafer/Anniversaries](https://github.com/pinkywafer/Anniversaries) ☆`196`
- WebUntis lessons, homework, and changes [JonasJoKuJonas/homeassistant-WebUntis](https://github.com/JonasJoKuJonas/homeassistant-WebUntis) ☆`160`
- Danish Aula school calendar, homework, and messages [scaarup/aula](https://github.com/scaarup/aula) ☆`130`
- Microsoft 365 calendar in Home Assistant [RogerSelwyn/MS365-Calendar](https://github.com/RogerSelwyn/MS365-Calendar) ☆`101`
- Upcoming events from an iCal feed [tybritten/ical-sensor-homeassistant](https://github.com/tybritten/ical-sensor-homeassistant) ☆`114`
- Calendars and sensors for rental check-in [tykeal/homeassistant-rental-control](https://github.com/tykeal/homeassistant-rental-control) ☆`83`
- Days until the next event in an ICS file [KoljaWindeler/ics](https://github.com/KoljaWindeler/ics) ☆`55`
- Swedish school lunch menus [Kaptensanders/skolmat](https://github.com/Kaptensanders/skolmat) ☆`33`
- Days until the next anniversary [amaximus/anniversary](https://github.com/amaximus/anniversary) ☆`17`
- Shabbat and holiday times, plus the Hebrew date [rt400/Jewish-Sabbaths-Holidays](https://github.com/rt400/Jewish-Sabbaths-Holidays) ☆`17`

<a id="integrations--cameras"></a>
**Cameras**

- NVR with realtime local object detection for IP cameras [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ☆`38,740`
- Low-latency camera streaming gateway [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) ☆`14,952`
- NVR that streams cameras to HomeKit, Google Home, and Alexa [koush/scrypted](https://github.com/koush/scrypted) ☆`6,343`
- Real-time camera streams over WebRTC [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) ☆`2,235`
- Adds Tapo cameras, doorbells, and chimes [JurajNyiri/HomeAssistant-Tapo-Control](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control) ☆`2,103`
- Asks a vision model about cameras, images, and video [valentinfrlch/ha-llmvision](https://github.com/valentinfrlch/ha-llmvision) ☆`1,547`
- UI and API to train and run facial recognition [jakowenko/double-take](https://github.com/jakowenko/double-take) ☆`1,450`
- Frigate sensors, cameras, and media browser [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) ☆`1,341`
- Dahua and Amcrest cameras, doorbells, and NVRs [rroller/dahua](https://github.com/rroller/dahua) ☆`591`
- Unofficial Arlo cameras, doorbells, lights, and alarms [twrecked/hass-aarlo](https://github.com/twrecked/hass-aarlo) ☆`492`
- Yi and Sonoff cameras running the yi-hack firmware [roleoroleo/yi-hack_ha_integration](https://github.com/roleoroleo/yi-hack_ha_integration) ☆`284`
- Hikvision NVR and camera streams, events, and alarms [maciej-or/hikvision_next](https://github.com/maciej-or/hikvision_next) ☆`230`
- Control Dahua VTO/VTH devices from Home Assistant [myhomeiot/DahuaVTO](https://github.com/myhomeiot/DahuaVTO) ☆`212`
- Imou cameras and switches, features frozen [user2684/imou_life](https://github.com/user2684/imou_life) ☆`165`
- Camera stream URL for go2rtc and Frigate [felipecrs/hass-expose-camera-stream-source](https://github.com/felipecrs/hass-expose-camera-stream-source) ☆`161`
- Hikvision doorbells and NVRs through Hik-Connect [tomasbedrich/home-assistant-hikconnect](https://github.com/tomasbedrich/home-assistant-hikconnect) ☆`82`
- Detects people with a thermal sensor and shows the image [TheRealWaldo/thermal](https://github.com/TheRealWaldo/thermal) ☆`78`
- Eufy Security add-on that replaces the old integration [mega-yfue/ha-eufy-sdk-addon](https://github.com/mega-yfue/ha-eufy-sdk-addon) ☆`61`
- Camera that shows a QR code [DeerMaximum/QR-Code-Generator](https://github.com/DeerMaximum/QR-Code-Generator) ☆`62`
- Camera that stores frames and plays them as MJPEG [evilmarty/mjpeg-timelapse](https://github.com/evilmarty/mjpeg-timelapse) ☆`29`
- Blue Iris cameras and sensors in Home Assistant [kramttocs/ha-blueiris](https://github.com/kramttocs/ha-blueiris) ☆`27`
- Beward doorbells as camera and sensor entities [Limych/ha-beward](https://github.com/Limych/ha-beward) ☆`26`
- Color detection in camera images [NickM-27/swatch-hass-integration](https://github.com/NickM-27/swatch-hass-integration) ☆`16`

<a id="integrations--cars"></a>
**Cars**

- Kia Connect and Hyundai Bluelink, EU, Canada, and US [Hyundai-Kia-Connect/kia_uvo](https://github.com/Hyundai-Kia-Connect/kia_uvo) ☆`1,013`
- Tesla vehicles via a third-party refresh token [alandtse/tesla](https://github.com/alandtse/tesla) ☆`796`
- Ford and Lincoln vehicles, new sign-in blocked [marq24/ha-fordpass](https://github.com/marq24/ha-fordpass) ☆`784`
- EU Volkswagen Connect, sign-in blocked [robinostlund/homeassistant-volkswagencarnet](https://github.com/robinostlund/homeassistant-volkswagencarnet) ☆`721`
- Audi range, mileage, locks, and pre-heating [audiconnect/audi_connect_ha](https://github.com/audiconnect/audi_connect_ha) ☆`390`
- FordPass vehicles, sign-in currently broken [itchannel/fordpass-ha](https://github.com/itchannel/fordpass-ha) ☆`391`
- Mercedes-Benz vehicles through the Mercedes app [ReneNulschDE/mbapi2020](https://github.com/ReneNulschDE/mbapi2020) ☆`366`
- Charges an EV in the cheapest electricity intervals [jonasbkarlsson/ev_smart_charging](https://github.com/jonasbkarlsson/ev_smart_charging) ☆`336`
- PSA and Leapmotor vehicle controls [andreadegiovine/homeassistant-stellantis-vehicles](https://github.com/andreadegiovine/homeassistant-stellantis-vehicles) ☆`324`
- Unofficial Polestar data, with some sensors empty [pypolestar/polestar_api](https://github.com/pypolestar/polestar_api) ☆`288`
- Integration for Toyota Motor (North America) connected services [widewing/ha-toyota-na](https://github.com/widewing/ha-toyota-na) ☆`180`
- Toyota vehicles in Europe, development stopped [DurgNomis-drol/ha_toyota](https://github.com/DurgNomis-drol/ha_toyota) ☆`171`
- NIU scooters and a last-track map [marcelwestrahome/home-assistant-niu-component](https://github.com/marcelwestrahome/home-assistant-niu-component) ☆`76`
- Porsche Connect vehicles [CJNE/ha-porscheconnect](https://github.com/CJNE/ha-porscheconnect) ☆`70`
- EV charging below the peak or on cheap hours, no new features [elden1337/hass-peaq](https://github.com/elden1337/hass-peaq) ☆`70`
- Nissan Leaf data sent by the LeafSpy phone app [jesserockz/ha-leafspy](https://github.com/jesserockz/ha-leafspy) ☆`38`
- Pandora and Benish location, lock, and engine [alryaz/hass-pandora-cas](https://github.com/alryaz/hass-pandora-cas) ☆`61`
- Tracks cars through the Bouncie web service [mandarons/ha-bouncie](https://github.com/mandarons/ha-bouncie) ☆`50`
- Pandora and Pandect cars via the unofficial p-on.ru API [turbulator/pandora-cas](https://github.com/turbulator/pandora-cas) ☆`49`
- Reads Vmoto and Super Soco power, battery, and location [drakhart/ha-vmoto-super-soco](https://github.com/drakhart/ha-vmoto-super-soco) ☆`18`
- Silence scooters [lorenzo-deluca/homeassistant-silence](https://github.com/lorenzo-deluca/homeassistant-silence) ☆`28`
- GeoRide tracker position and lock [ptimatth/GeorideHA](https://github.com/ptimatth/GeorideHA) ☆`25`

<a id="integrations--chargers"></a>
**Chargers**

- OCPP 1.6 and 2.0.1 chargers, 2.1 experimental [lbbrhzn/ocpp](https://github.com/lbbrhzn/ocpp) ☆`423`
- Controls Easee EV chargers and equalizers [nordicopen/easee_hass](https://github.com/nordicopen/easee_hass) ☆`291`
- Zaptec chargers through the Zaptec cloud [custom-components/zaptec](https://github.com/custom-components/zaptec) ☆`139`
- Go-e HOME+, HOMEfix, and Gemini over MQTT [syssi/homeassistant-goecharger-mqtt](https://github.com/syssi/homeassistant-goecharger-mqtt) ☆`133`
- Hypervolt charger, solar and tariff control [gndean/home-assistant-hypervolt-charger](https://github.com/gndean/home-assistant-hypervolt-charger) ☆`104`
- ChargePoint home charger, account, and public stations [mbillow/ha-chargepoint](https://github.com/mbillow/ha-chargepoint) ☆`91`
- Controls a local go-eCharger over API v1 [cathiele/homeassistant-goecharger](https://github.com/cathiele/homeassistant-goecharger) ☆`99`
- Pod Point charger status and schedule [mattrayner/pod-point-home-assistant-component](https://github.com/mattrayner/pod-point-home-assistant-component) ☆`41`
- Evnex chargers through the Evnex cloud [hardbyte/ha-evnex](https://github.com/hardbyte/ha-evnex) ☆`36`
- Charge Amps chargers, community maintained [hass-chargeamps/hass-chargeamps](https://github.com/hass-chargeamps/hass-chargeamps) ☆`41`
- Controls a Garo wallbox [sockless-coding/garo_wallbox](https://github.com/sockless-coding/garo_wallbox) ☆`26`

<a id="integrations--climate"></a>
**Climate**

- Room climate control that learns the room [snazzybean/roommind](https://github.com/snazzybean/roommind) ☆`696`
- Controls Xiaomi Mi pedestal fans [syssi/xiaomi_fan](https://github.com/syssi/xiaomi_fan) ☆`510`
- Xiaomi purifiers, humidifiers, fans, and fresh-air units [syssi/xiaomi_airpurifier](https://github.com/syssi/xiaomi_airpurifier) ☆`502`
- Controls Wi-Fi Dyson devices [libdyson-wg/ha-dyson](https://github.com/libdyson-wg/ha-dyson) ☆`456`
- Controls Panasonic Smart App devices, not Comfort Cloud [osk2/panasonic_smart_app](https://github.com/osk2/panasonic_smart_app) ☆`142`
- Flair vents, pucks, and rooms [RobertD502/home-assistant-flair](https://github.com/RobertD502/home-assistant-flair) ☆`141`
- Gecko in.touch2 spas on the local network [gazoodle/gecko-home-assistant](https://github.com/gazoodle/gecko-home-assistant) ☆`137`
- Midea EVA II PRO and Comfee dehumidifier [barban-dev/homeassistant-midea-dehumidifier](https://github.com/barban-dev/homeassistant-midea-dehumidifier) ☆`113`
- Reads a Kamstrup 403 meter through an optical eye [golles/ha-kamstrup_403](https://github.com/golles/ha-kamstrup_403) ☆`92`
- Detects a fast humidity rise, for bathroom fans [Corsw/homeassistant-generic-hygrostat](https://github.com/Corsw/homeassistant-generic-hygrostat) ☆`98`
- Controls Deye dehumidifiers through the Deye cloud [stackia/ha-deye-dehumidifier](https://github.com/stackia/ha-deye-dehumidifier) ☆`85`
- Nilan CTS602 ventilation over Modbus [veista/nilan](https://github.com/veista/nilan) ☆`84`
- Technische Alternative C.M.I. sensor values [DeerMaximum/Technische-Alternative-CMI](https://github.com/DeerMaximum/Technische-Alternative-CMI) ☆`69`
- Coast Spas over the bwa Wi-Fi module [plmilord/Hass.io-custom-component-spaclient](https://github.com/plmilord/Hass.io-custom-component-spaclient) ☆`51`
- Controls Heatzy pilot-wire modules for electric heaters [cyr-ius/hass-heatzy](https://github.com/cyr-ius/hass-heatzy) ☆`49`
- Intex spas for the Intex Link app [mathieu-mp/homeassistant-intex-spa](https://github.com/mathieu-mp/homeassistant-intex-spa) ☆`62`
- Controls a Duepi Evo pellet stove over Wi-Fi [aceindy/Duepi_EVO](https://github.com/aceindy/Duepi_EVO) ☆`41`
- Controls Thermia and Danfoss pumps via ThermIQ hardware [ThermIQ/thermiq_mqtt-ha](https://github.com/ThermIQ/thermiq_mqtt-ha) ☆`31`
- Controls a Mila air purifier and its air sensors [sanghviharshit/ha-mila](https://github.com/sanghviharshit/ha-mila) ☆`50`
- Controls LUNOS heat-recovery fans through relays [rsnodgrass/hass-lunos](https://github.com/rsnodgrass/hass-lunos) ☆`32`
- Controls Atrea ventilation units [JurajNyiri/HomeAssistant-Atrea](https://github.com/JurajNyiri/HomeAssistant-Atrea) ☆`28`
- Qubino wire-pilot heater modes [piitaya/home-assistant-qubino-wire-pilot](https://github.com/piitaya/home-assistant-qubino-wire-pilot) ☆`28`
- Readings from a FreeAir Connect unit [mampfes/ha_freeair_connect](https://github.com/mampfes/ha_freeair_connect) ☆`28`
- Controls Siku, Duka, Oxxify, and Blauberg fans [hmn/siku-integration](https://github.com/hmn/siku-integration) ☆`26`
- Vaillant vSmart from the China Vaillant+ app [daxingplay/home-assistant-vaillant-plus](https://github.com/daxingplay/home-assistant-vaillant-plus) ☆`21`
- Water heater from a temperature sensor and a switch [dgomes/ha_generic_water_heater](https://github.com/dgomes/ha_generic_water_heater) ☆`16`
- Home Assistant component for Trondheim renholdsverk pickups. [jonkristian/wasteplan_trv](https://github.com/jonkristian/wasteplan_trv) ☆`16`
- Local Evonic, European Home, and Element4 fires [greghesp/ha-evonic](https://github.com/greghesp/ha-evonic) ☆`20`
- How long to open a window to limit mold [HrGaertner/HA-vent-optimization](https://github.com/HrGaertner/HA-vent-optimization) ☆`18`

<a id="integrations--covers"></a>
**Covers**

- Rollease shades through a local Pulse v2 hub [sillyfrog/Automate-Pulse-v2](https://github.com/sillyfrog/Automate-Pulse-v2) ☆`48`
- Selve covers through a local USB-RF gateway [Kannix2005/homeassistant-selve](https://github.com/Kannix2005/homeassistant-selve) ☆`23`

<a id="integrations--energy"></a>
**Energy**

- Estimates power and energy without a plug [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) ☆`1,683`
- Reads a meter pulse LED with an ESPHome sensor [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) ☆`1,286`
- EcoFlow stations through the EcoFlow cloud [tolwi/hassio-ecoflow-cloud](https://github.com/tolwi/hassio-ecoflow-cloud) ☆`939`
- Minute-by-minute power from an Emporia Vue [magico13/ha-emporia-vue](https://github.com/magico13/ha-emporia-vue) ☆`777`
- Local EcoFlow stations and chargers over Bluetooth [rabits/ha-ef-ble](https://github.com/rabits/ha-ef-ble) ☆`455`
- Spanish Datadis use, generation, and peak power [uvejota/homeassistant-edata](https://github.com/uvejota/homeassistant-edata) ☆`344`
- Reads a Victron GX over Modbus TCP [sfstar/hass-victron](https://github.com/sfstar/hass-victron) ☆`325`
- Hydro-Quebec Hilo thermostats, use, and challenges [dvd-dev/hilo](https://github.com/dvd-dev/hilo) ☆`259`
- WienerNetze smart meter sensors [DarwinsBuddy/WienerNetzeSmartmeter](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter) ☆`230`
- Simulates home-battery savings from import and export [hif2k1/battery_sim](https://github.com/hif2k1/battery_sim) ☆`231`
- Myenergi hub devices: Zappi, Eddi, and Harvi [CJNE/ha-myenergi](https://github.com/CJNE/ha-myenergi) ☆`223`
- Danish electricity use from eloverblik.dk [JonasPed/homeassistant-eloverblik](https://github.com/JonasPed/homeassistant-eloverblik) ☆`215`
- Tauron use, generation [PiotrMachowski/Home-Assistant-custom-components-Tauron-AMIplus](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Tauron-AMIplus) ☆`234`
- Power meter integration for AMS, HAN, and P1 [toreamun/amshan-homeassistant](https://github.com/toreamun/amshan-homeassistant) ☆`179`
- French Enedis electricity consumption [saniho/apiEnedis](https://github.com/saniho/apiEnedis) ☆`175`
- South African load-shedding times from Eskom [wernerhp/ha.integration.load_shedding](https://github.com/wernerhp/ha.integration.load_shedding) ☆`130`
- EVN Vietnam electricity use, all regions [trvqhuy/nestup_evn](https://github.com/trvqhuy/nestup_evn) ☆`100`
- Spanish i-DE electricity use, advanced account [ldotlopez/ha-ideenergy](https://github.com/ldotlopez/ha-ideenergy) ☆`101`
- Taipower 60-day bill from kWh [cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant](https://github.com/cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant) ☆`81`
- French RTE EcoWatt grid signal for coming days [kamaradclimber/rte-ecowatt](https://github.com/kamaradclimber/rte-ecowatt) ☆`72`
- Leviton smart breakers and Decora Wi-Fi devices [rwoldberg/ldata-ha](https://github.com/rwoldberg/ldata-ha) ☆`67`
- Eskom load-shedding status and schedule [swartjean/ha-eskom-loadshedding](https://github.com/swartjean/ha-eskom-loadshedding) ☆`80`
- Ontario electricity and gas rates from OEB open data [jrfernandes/ontario_energy_board](https://github.com/jrfernandes/ontario_energy_board) ☆`78`
- PGNiG gas use through the Orlen eBOK API [pawelhulek/pgnig-sensor](https://github.com/pawelhulek/pgnig-sensor) ☆`58`
- Inter RAO personal account data [alryaz/hass-lkcomu-interrao](https://github.com/alryaz/hass-lkcomu-interrao) ☆`72`
- District-heating use from eforsyning.dk [kpoppel/homeassistant-eforsyning](https://github.com/kpoppel/homeassistant-eforsyning) ☆`50`
- Norwegian and Swedish meters through an M-Bus adapter [turbokongen/hass-AMS](https://github.com/turbokongen/hass-AMS) ☆`46`
- Ferroamp MQTT sensors for EnergyHub, SSO, ESM and ESO [henricm/ha-ferroamp](https://github.com/henricm/ha-ferroamp) ☆`41`
- OilFox tank level through the customer API [chises/ha-oilfox](https://github.com/chises/ha-oilfox) ☆`43`
- Ista EcoTrend consumption data [Ludy87/ecotrend-ista](https://github.com/Ludy87/ecotrend-ista) ☆`39`
- Wibeee and Mirubee circuit power monitors [luuuis/hass_wibeee](https://github.com/luuuis/hass_wibeee) ☆`32`
- Schneider PowerTag circuit current, voltage, and power [Breina/PowerTagGateway](https://github.com/Breina/PowerTagGateway) ☆`29`
- WattBox power status [eseglem/hass-wattbox](https://github.com/eseglem/hass-wattbox) ☆`22`
- Kingspan Watchman oil tank level [masaccio/ha-kingspan-watchman-sensit](https://github.com/masaccio/ha-kingspan-watchman-sensit) ☆`21`
- GCE Eco-Devices electricity meter inputs [Aohzan/ecodevices](https://github.com/Aohzan/ecodevices) ☆`20`
- Geo Together smart meters over Wi-Fi [mmillmor/geo_home](https://github.com/mmillmor/geo_home) ☆`34`
- Reads Echelon meters via the Dabbler [jnxxx/homeassistant-dabblerdk_powermeterreader](https://github.com/jnxxx/homeassistant-dabblerdk_powermeterreader) ☆`19`
- Australian NEM data from OpenElectricity [bacco007/sensor.opennem](https://github.com/bacco007/sensor.opennem) ☆`19`
- Cape Town load-shedding stage and schedule [tinuva/ha-coct-loadshedding](https://github.com/tinuva/ha-coct-loadshedding) ☆`19`

<a id="integrations--finance"></a>
**Finance**

- Yahoo Finance quotes, mainly for the US [iprak/yahoofinance](https://github.com/iprak/yahoofinance) ☆`124`
- Too Good To Go stock for saved favorites [Chouffy/home_assistant_tgtg](https://github.com/Chouffy/home_assistant_tgtg) ☆`101`
- Avanza stock quotes, some fields still broken [custom-components/sensor.avanza_stock](https://github.com/custom-components/sensor.avanza_stock) ☆`72`
- Cryptocurrency prices from CoinGecko [heyajohnny/cryptoinfo](https://github.com/heyajohnny/cryptoinfo) ☆`63`
- Bunq balances, cards, and transfers [ben8p/home-assistant-bunq-balance-sensors](https://github.com/ben8p/home-assistant-bunq-balance-sensors) ☆`21`

<a id="integrations--fuel"></a>
**Fuel**

- Fuel prices at stations in France [Aohzan/hass-prixcarburant](https://github.com/Aohzan/hass-prixcarburant) ☆`57`
- Fuel prices at gas stations in Spain [miguelangellv/ha-gas-station-spain](https://github.com/miguelangellv/ha-gas-station-spain) ☆`62`
- Portugal fuel prices from DGEG [netsoft-ruidias/ha-custom-component-precoscombustiveis](https://github.com/netsoft-ruidias/ha-custom-component-precoscombustiveis) ☆`36`
- Cheapest fuel stations in Europe and the US [myTselection/Carbu_com](https://github.com/myTselection/Carbu_com) ☆`40`
- Danish fuel prices from eight companies [J-Lindvig/Fuelprices_DK](https://github.com/J-Lindvig/Fuelprices_DK) ☆`21`

<a id="integrations--health"></a>
**Health**

- Garmin Connect steps, sleep, and heart rate [cyberjunky/home-assistant-garmin_connect](https://github.com/cyberjunky/home-assistant-garmin_connect) ☆`600`
- Calculates body composition from weight and impedance [dckiller51/bodymiscale](https://github.com/dckiller51/bodymiscale) ☆`358`
- Daily CPAP data from ResMed myAir [prestomation/resmed_myair_sensors](https://github.com/prestomation/resmed_myair_sensors) ☆`212`
- Integration for Peloton: live workout sensors [edwork/homeassistant-peloton-sensor](https://github.com/edwork/homeassistant-peloton-sensor) ☆`104`
- Baby Buddy sensors, timers, and data entries [jcgoette/baby_buddy_homeassistant](https://github.com/jcgoette/baby_buddy_homeassistant) ☆`99`
- Zwift ride power, heart rate, and online state [snicker/zwift_hass](https://github.com/snicker/zwift_hass) ☆`79`
- Publishes Apple Health and Watch readings as sensors [gregt1993/Health_Bridge](https://github.com/gregt1993/Health_Bridge) ☆`61`
- Medtronic Carelink glucose and pump data [yo-han/Home-Assistant-Carelink](https://github.com/yo-han/Home-Assistant-Carelink) ☆`43`
- Polar account data from AccessLink [Aohzan/hass-polar](https://github.com/Aohzan/hass-polar) ☆`24`

<a id="integrations--heating"></a>
**Heating**

- TRV using a room sensor, with open-window shutoff [KartoffelToby/better_thermostat](https://github.com/KartoffelToby/better_thermostat) ☆`1,624`
- Virtual thermostat for windows, motion, and presence [jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat) ☆`1,338`
- PID thermostat for heaters, coolers, and valves [ScratMan/HASmartThermostat](https://github.com/ScratMan/HASmartThermostat) ☆`550`
- MyVAILLANT and MiGo Link heat pumps and boilers [signalkraft/mypyllant-component](https://github.com/signalkraft/mypyllant-component) ☆`361`
- Bosch and Buderus thermostats [bosch-thermostat/home-assistant-bosch-custom-component](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component) ☆`332`
- Local Drayton Wiser heating, lights, and blinds [asantaga/wiserHomeAssistantPlatform](https://github.com/asantaga/wiserHomeAssistantPlatform) ☆`338`
- OpenTherm and EMS-ESP thermostat for compatible gateways [Alexwijn/SAT](https://github.com/Alexwijn/SAT) ☆`275`
- Heat, cool, openings, and floor-limit thermostat [swingerman/ha-dual-smart-thermostat](https://github.com/swingerman/ha-dual-smart-thermostat) ☆`242`
- Carrier Infinity and Bryant thermostats via the cloud [dahlb/ha_carrier](https://github.com/dahlb/ha_carrier) ☆`118`
- Stiebel Eltron heat pumps over local Modbus [pail23/stiebel_eltron_isg_component](https://github.com/pail23/stiebel_eltron_isg_component) ☆`111`
- Heat pumps on a HeishaMon MQTT gateway [kamaradclimber/heishamon-homeassistant](https://github.com/kamaradclimber/heishamon-homeassistant) ☆`110`
- Controls a Sensi thermostat via the unofficial app API [iprak/sensi](https://github.com/iprak/sensi) ☆`116`
- Remeha Home thermostats, also some BDR Thermea brands [msvisser/remeha_home](https://github.com/msvisser/remeha_home) ☆`119`
- Local Daikin Altherma heat pumps over LAN [tadasdanielius/daikin_altherma](https://github.com/tadasdanielius/daikin_altherma) ☆`102`
- Target temperature follows a sensor [custom-components/climate.programmable_thermostat](https://github.com/custom-components/climate.programmable_thermostat) ☆`117`
- Danfoss Ally and Icon thermostats via the gateway [MTrab/danfoss_ally](https://github.com/MTrab/danfoss_ally) ☆`85`
- Local Oekofen boilers and GreenFOX heat pumps [dominikamann/oekofen-pellematic-compact](https://github.com/dominikamann/oekofen-pellematic-compact) ☆`76`
- Vaillant vSMART thermostat and boiler [MislavMandaric/home-assistant-vaillant-vsmart](https://github.com/MislavMandaric/home-assistant-vaillant-vsmart) ☆`91`
- Weishaupt heating sensors from the WEM portal [erikkastelec/hass-WEM-Portal](https://github.com/erikkastelec/hass-WEM-Portal) ☆`69`
- Controls Innova 2.0 and AirLeaf heat pumps [danielrivard/homeassistant-innova](https://github.com/danielrivard/homeassistant-innova) ☆`57`
- Local Plum ecoMAX boilers over RS-485 [denpamusic/homeassistant-plum-ecomax](https://github.com/denpamusic/homeassistant-plum-ecomax) ☆`55`
- Controls a rooted Toon thermostat [cyberjunky/home-assistant-toon_climate](https://github.com/cyberjunky/home-assistant-toon_climate) ☆`53`
- Controls Floureon, Beok, and similar Wi-Fi thermostats [algirdasc/hass-floureon](https://github.com/algirdasc/hass-floureon) ☆`50`
- Controls Warmup underfloor heating [ha-warmup/warmup](https://github.com/ha-warmup/warmup) ☆`44`
- Thermia heat pumps through the online API [klejejs/ha-thermia-heat-pump-integration](https://github.com/klejejs/ha-thermia-heat-pump-integration) ☆`58`
- Controls a Wavin Sentio floor-heating system [djerik/wavinsentio-ha](https://github.com/djerik/wavinsentio-ha) ☆`38`
- Controls Ebeco Wi-Fi thermostats through the cloud [joggs/home_assistant_ebeco](https://github.com/joggs/home_assistant_ebeco) ☆`37`
- Heliotherm and Brotje NEO heat pumps [mbuchber/ha_heliotherm](https://github.com/mbuchber/ha_heliotherm) ☆`29`
- Solarfocus heat pumps, boilers, and hot water [LavermanJJ/home-assistant-solarfocus](https://github.com/LavermanJJ/home-assistant-solarfocus) ☆`30`
- OJ Microline floor thermostats [robbinjanssen/home-assistant-ojmicroline-thermostat](https://github.com/robbinjanssen/home-assistant-ojmicroline-thermostat) ☆`20`
- Local ATAG One thermostat, heating only [herikw/home-assistant-custom-components](https://github.com/herikw/home-assistant-custom-components) ☆`17`
- Uponor Smatrix thermostats on the local gateway [dave-code-ruiz/uhomeuponor](https://github.com/dave-code-ruiz/uhomeuponor) ☆`26`

<a id="integrations--lighting"></a>
**Lighting**

- Adjusts light brightness and color from the sun [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) ☆`3,635`
- Syncs light color temperature with daylight [claytonjn/hass-circadian_lighting](https://github.com/claytonjn/hass-circadian_lighting) ☆`912`
- Govee lights and switches, fixes only [LaggAt/hacs-govee](https://github.com/LaggAt/hacs-govee) ☆`369`
- BLE LED strips and bulbs: ELK, MELK, LEDBLE, and Xrocker [dave-code-ruiz/elkbledom](https://github.com/dave-code-ruiz/elkbledom) ☆`233`
- Philips Hue Play HDMI sync boxes [mvdwetering/huesyncbox](https://github.com/mvdwetering/huesyncbox) ☆`167`
- BLE LED controllers, including SP107E and BanlanX [monty68/uniled](https://github.com/monty68/uniled) ☆`145`
- AwoX and Eglo mesh lights, development on hold [fsaris/home-assistant-awox](https://github.com/fsaris/home-assistant-awox) ☆`94`
- Xiaomi Philips bulbs, ceiling lamps, and EyeCare [syssi/philipslight](https://github.com/syssi/philipslight) ☆`74`
- Razer Chroma lights through the Chroma SDK [Vaskivskyi/ha-chroma](https://github.com/Vaskivskyi/ha-chroma) ☆`31`
- JellyFish Lighting zones, colors, and patterns [bdunn44/hass-jellyfish-lighting](https://github.com/bdunn44/hass-jellyfish-lighting) ☆`21`
- Skydance lighting Wi-Fi relay [tomasbedrich/home-assistant-skydance](https://github.com/tomasbedrich/home-assistant-skydance) ☆`16`
- Juwel aquarium HeliaLux light [MrSleeps/Juwel-HeliaLux-Home-Assistant-Custom-Component](https://github.com/MrSleeps/Juwel-HeliaLux-Home-Assistant-Custom-Component) ☆`20`

<a id="integrations--mail"></a>
**Mail**

- Today's packages and USPS mail images [moralmunky/Home-Assistant-Mail-And-Packages](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages) ☆`908`
- PostNord and Citymail days for a Swedish postcode [DSorlov/swemail](https://github.com/DSorlov/swemail) ☆`51`
- Microsoft 365 mail in Home Assistant [RogerSelwyn/MS365-Mail](https://github.com/RogerSelwyn/MS365-Mail) ☆`20`
- Posten delivery day for a Norwegian address [BobTheShoplifter/HomeAssistant-Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten) ☆`43`

<a id="integrations--media"></a>
**Media**

- Library manager for music and speakers [music-assistant/server](https://github.com/music-assistant/server) ☆`3,479`
- Amazon Echo control through the unofficial API [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) ☆`2,021`
- Yandex speakers, local or cloud by model [AlexxIT/YandexStation](https://github.com/AlexxIT/YandexStation) ☆`2,051`
- Browser as a player, camera, and dashboard [thomasloven/hass-browser_mod](https://github.com/thomasloven/hass-browser_mod) ☆`1,869`
- Exposes Home Assistant devices to Alice and Marusia [dext0r/yandex_smart_home](https://github.com/dext0r/yandex_smart_home) ☆`1,114`
- Samsung TVs from 2016, with SmartThings [ollo69/ha-samsungtv-smart](https://github.com/ollo69/ha-samsungtv-smart) ☆`690`
- Google Home and Nest speakers: alarms, timers and Bluetooth [leikoilja/ha-google-home](https://github.com/leikoilja/ha-google-home) ☆`585`
- Keeps a dashboard on a Chromecast display [b0mbays/continuously_casting_dashboards](https://github.com/b0mbays/continuously_casting_dashboards) ☆`540`
- Casts a web page to a Chromecast [AlexxIT/DashCast](https://github.com/AlexxIT/DashCast) ☆`281`
- Media player from on, off, and play actions [Sennevds/media_player.template](https://github.com/Sennevds/media_player.template) ☆`152`
- Shairport Sync player over MQTT [parautenbach/hass-shairport-sync](https://github.com/parautenbach/hass-shairport-sync) ☆`123`
- Yamaha receivers over the YNCA protocol [mvdwetering/yamaha_ynca](https://github.com/mvdwetering/yamaha_ynca) ☆`117`
- Sonos alert clips over the cloud, music keeps playing [jjlawren/sonos_cloud](https://github.com/jjlawren/sonos_cloud) ☆`142`
- Sky Q boxes in the UK, Germany, and Italy [RogerSelwyn/Home_Assistant_SkyQ_MediaPlayer](https://github.com/RogerSelwyn/Home_Assistant_SkyQ_MediaPlayer) ☆`112`
- LG Horizon boxes: Ziggo, Telenet, Virgin, Sunrise [Sholofly/lghorizon](https://github.com/Sholofly/lghorizon) ☆`87`
- NETGEAR Meural Canvas as a media player [GuySie/ha-meural](https://github.com/GuySie/ha-meural) ☆`72`
- Trakt calendar for the upcoming media card [dylandoamaral/trakt-integration](https://github.com/dylandoamaral/trakt-integration) ☆`62`
- BenQ projectors over serial or the network [rrooggiieerr/homeassistant-benqprojector](https://github.com/rrooggiieerr/homeassistant-benqprojector) ☆`61`
- HiFiBerry OS player over AudioControl [willholdoway/hifiberry](https://github.com/willholdoway/hifiberry) ☆`54`
- Zidoo and Eversolo players, with a media browser [wizmo2/zidoo-player](https://github.com/wizmo2/zidoo-player) ☆`45`
- Starts Spotify on an idle Chromecast or Connect device [Mincka/spotcast](https://github.com/Mincka/spotcast) ☆`40`
- Bang & Olufsen Master Link and BeoLink gateways [giachello/mlgw](https://github.com/giachello/mlgw) ☆`36`
- Bang & Olufsen speakers and TVs from 2015 on [giachello/beoplay](https://github.com/giachello/beoplay) ☆`32`
- Local KEF wireless speakers, no cloud [N0ciple/hass-kef-connector](https://github.com/N0ciple/hass-kef-connector) ☆`32`
- Orange Livebox TV in France, the Caribbean, and Poland [AkA57/liveboxtvuhd](https://github.com/AkA57/liveboxtvuhd) ☆`44`
- Teufel Raumfeld speakers, playback, and groups [B5r1oJ0A9G/teufel_raumfeld](https://github.com/B5r1oJ0A9G/teufel_raumfeld) ☆`43`
- Xantech, Dayton, and Sonance multi-zone amps [rsnodgrass/hass-xantech](https://github.com/rsnodgrass/hass-xantech) ☆`23`
- Kodi library data for playlist and search cards [jtbgroup/kodi-media-sensors](https://github.com/jtbgroup/kodi-media-sensors) ☆`18`
- Tdarr server, nodes, and libraries [itchannel/tdarr_ha](https://github.com/itchannel/tdarr_ha) ☆`32`
- Volume across several media player zones [Petro31/ha-integration-multizone-controller](https://github.com/Petro31/ha-integration-multizone-controller) ☆`16`
- SVT Play programs and channels [lindell/home-assistant-svt-play](https://github.com/lindell/home-assistant-svt-play) ☆`33`
- Virgin Media TiVo boxes and channel list [bertbert72/HomeAssistant_VirginTivo](https://github.com/bertbert72/HomeAssistant_VirginTivo) ☆`29`
- Freebox Player remote over the network [Pouzor/freebox_player](https://github.com/Pouzor/freebox_player) ☆`22`
- Nuvo Grand Concerto and Essentia amp over serial [sprocket-9/hacs-nuvo-serial](https://github.com/sprocket-9/hacs-nuvo-serial) ☆`17`
- Plays audio on a Xiaomi vacuum with a sound server [definitio/ha-sox](https://github.com/definitio/ha-sox) ☆`26`
- TV4 Play programs [lindell/home-assistant-tv4-play](https://github.com/lindell/home-assistant-tv4-play) ☆`20`
- (deprecated) custom integration for Music Assistant [music-assistant/hass-music-assistant](https://github.com/music-assistant/hass-music-assistant) ☆`17`

<a id="integrations--network"></a>
**Network**

- Links multiple home-assistant instances [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) ☆`1,303`
- OpenID Connect authentication provider [christiaangoossens/hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth) ☆`1,207`
- Pi-hole v6 stats and extra controls [bastgau/ha-pi-hole-v6](https://github.com/bastgau/ha-pi-hole-v6) ☆`531`
- Mikrotik interfaces, traffic, and clients [tomaae/homeassistant-mikrotik_router](https://github.com/tomaae/homeassistant-mikrotik_router) ☆`482`
- TP-Link and Mercusys routers [AlexandrErohin/home-assistant-tplink-router](https://github.com/AlexandrErohin/home-assistant-tplink-router) ☆`426`
- TP-Link Deco nodes and clients over the LAN [amosyuen/ha-tplink-deco](https://github.com/amosyuen/ha-tplink-deco) ☆`312`
- Monitor and control your AsusWRT-powered router [Vaskivskyi/ha-asusrouter](https://github.com/Vaskivskyi/ha-asusrouter) ☆`270`
- PfSense firewall status over XML-RPC [travisghansen/hass-pfsense](https://github.com/travisghansen/hass-pfsense) ☆`248`
- OIDC sign-in, including Keycloak and Authentik [cavefire/hass-openid](https://github.com/cavefire/hass-openid) ☆`219`
- Ubiquiti EdgeOS routers, community fixes only [elad-bar/ha-edgeos](https://github.com/elad-bar/ha-edgeos) ☆`147`
- Orange Livebox router traffic, Wi-Fi, and clients [cyr-ius/hass-livebox-component](https://github.com/cyr-ius/hass-livebox-component) ☆`98`
- Google Wifi points and their internet link [djtimca/hagooglewifi](https://github.com/djtimca/hagooglewifi) ☆`92`
- Status, switches, and clients on an iKuai router [dscao/ikuai](https://github.com/dscao/ikuai) ☆`95`
- Huawei mesh routers and clients over the LAN [vmakeev/huawei_mesh_router](https://github.com/vmakeev/huawei_mesh_router) ☆`82`
- On and off state of UPnP devices on the LAN [rytilahti/homeassistant-upnp-availability](https://github.com/rytilahti/homeassistant-upnp-availability) ☆`28`
- Telenet and BASE internet and mobile use [myTselection/telenet_telemeter](https://github.com/myTselection/telenet_telemeter) ☆`38`
- Local Netgear WAX access points and SSIDs [rroller/netgear](https://github.com/rroller/netgear) ☆`21`
- Keeps an OVH DynHost name on the current IP [GuilleGF/hassio-ovh](https://github.com/GuilleGF/hassio-ovh) ☆`23`

<a id="integrations--other"></a>
**Other**

- Official Xiaomi Home devices [XiaoMi/ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home) ☆`22,461`
- Installs, updates, and finds custom integrations [hacs/integration](https://github.com/hacs/integration) ☆`7,905`
- Local Tuya devices over Wi-Fi, without the cloud [make-all/tuya-local](https://github.com/make-all/tuya-local) ☆`3,898`
- Local Tuya switches, lights, covers, fans, and climate [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) ☆`4,058`
- Sonoff eWeLink devices over LAN or the cloud [AlexxIT/SonoffLAN](https://github.com/AlexxIT/SonoffLAN) ☆`3,376`
- Finds broken automations, devices, and entities [frenck/spook](https://github.com/frenck/spook) ☆`2,725`
- Wyze bulbs and plugs through the unofficial API [SecKatie/ha-wyzeapi](https://github.com/SecKatie/ha-wyzeapi) ☆`1,021`
- Tapo plugs, bulbs, light strips, and switches [petretiandrea/home-assistant-tapo-p100](https://github.com/petretiandrea/home-assistant-tapo-p100) ☆`993`
- Tracks plant health from sensors and species data [Olen/homeassistant-plant](https://github.com/Olen/homeassistant-plant) ☆`902`
- Controls Meross switches, lights, and covers [albertogeniola/meross-homeassistant](https://github.com/albertogeniola/meross-homeassistant) ☆`864`
- Meross devices over LAN, local MQTT, or the cloud [krahabb/meross_lan](https://github.com/krahabb/meross_lan) ☆`784`
- Local HomeMatic hubs, including OpenCCU [SukramJ/homematicip_local](https://github.com/SukramJ/homematicip_local) ☆`621`
- Shelly devices, development stopped, core covers this [StyraHem/ShellyForHASS](https://github.com/StyraHem/ShellyForHASS) ☆`633`
- Flights overhead and chosen aircraft [AlexandrErohin/home-assistant-flightradar24](https://github.com/AlexandrErohin/home-assistant-flightradar24) ☆`593`
- Plant species and care data from OpenPlantbook [Olen/home-assistant-openplantbook](https://github.com/Olen/home-assistant-openplantbook) ☆`582`
- Several sensors from one HTML, XML, or JSON page [danieldotnl/ha-multiscrape](https://github.com/danieldotnl/ha-multiscrape) ☆`465`
- Docker host and container stats, start and stop [ualex73/monitor_docker](https://github.com/ualex73/monitor_docker) ☆`419`
- Handles wireless switch button presses [macpit/Home-Assistant-Switch-Manager](https://github.com/macpit/Home-Assistant-Switch-Manager) ☆`414`
- Live sports scores from ESPN [vasqued2/ha-teamtracker](https://github.com/vasqued2/ha-teamtracker) ☆`398`
- Average of sensors now, or over a time span [Limych/ha-average](https://github.com/Limych/ha-average) ☆`414`
- Zigbee Toolkit - service for "rare" Zigbee operations using ZHA [mdeweerd/zha-toolkit](https://github.com/mdeweerd/zha-toolkit) ☆`318`
- Timed automations for lights and other entities [danobot/entity-controller](https://github.com/danobot/entity-controller) ☆`319`
- Variables set by hand, a template, or SQL [snarky-snark/home-assistant-variables](https://github.com/snarky-snark/home-assistant-variables) ☆`317`
- Raspberry Pi GPIO, removed from core in 2022.6 [thecode/ha-rpi_gpio](https://github.com/thecode/ha-rpi_gpio) ☆`278`
- ECHONET Lite climate, fans, sensors, switches [scottyphillips/echonetlite_homeassistant](https://github.com/scottyphillips/echonetlite_homeassistant) ☆`263`
- Grocy chores, meals, and stock, maintained elsewhere [custom-components/grocy](https://github.com/custom-components/grocy) ☆`250`
- Virtual devices, mock hardware, and physics simulation engines [twrecked/hass-virtual](https://github.com/twrecked/hass-virtual) ☆`232`
- Extends the Lovelace YAML parser [thomasloven/hass-lovelace_gen](https://github.com/thomasloven/hass-lovelace_gen) ☆`242`
- Hatch Rest and Restore sound machines [dahlb/ha_hatch](https://github.com/dahlb/ha_hatch) ☆`200`
- RSS feed items for a list card [custom-components/feedparser](https://github.com/custom-components/feedparser) ☆`185`
- Retries an action until it succeeds [amitfin/retry](https://github.com/amitfin/retry) ☆`177`
- Publishes entity state changes to Elasticsearch [legrego/homeassistant-elasticsearch](https://github.com/legrego/homeassistant-elasticsearch) ☆`163`
- CODESYS PLC: lights and blinds over MQTT [MichielVanwelsenaere/HomeAutomation.CoDeSys3](https://github.com/MichielVanwelsenaere/HomeAutomation.CoDeSys3) ☆`150`
- Sinope devices on a GT130 gateway or Wi-Fi [claudegel/sinope-130](https://github.com/claudegel/sinope-130) ☆`137`
- Variables with a history of past values [Wibias/hass-variables](https://github.com/Wibias/hass-variables) ☆`122`
- SmartRent locks, thermostats, sensors, switches [ZacheryThomas/homeassistant-smartrent](https://github.com/ZacheryThomas/homeassistant-smartrent) ☆`133`
- Breaks out specified attribute from other entities [pilotak/homeassistant-attributes](https://github.com/pilotak/homeassistant-attributes) ☆`112`
- Raw Xiaomi MiIO commands for reverse engineering [syssi/xiaomi_raw](https://github.com/syssi/xiaomi_raw) ☆`110`
- SIP and PJSIP endpoints from an Asterisk server [TECH7Fox/asterisk-hass-integration](https://github.com/TECH7Fox/asterisk-hass-integration) ☆`104`
- HP printers, community fixes only [elad-bar/ha-hpprinter](https://github.com/elad-bar/ha-hpprinter) ☆`115`
- Daily min, max, sum, or average, reset at midnight [jeroenterheerdt/HADailySensor](https://github.com/jeroenterheerdt/HADailySensor) ☆`103`
- Saves a state to restore later [PiotrMachowski/Home-Assistant-custom-components-Saver](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Saver) ☆`105`
- Live NHL scores for one team [JayBlackedOut/hass-nhlapi](https://github.com/JayBlackedOut/hass-nhlapi) ☆`81`
- Pings healthchecks.io and shows the status [custom-components/healthchecksio](https://github.com/custom-components/healthchecksio) ☆`80`
- Microsoft 365 to-do tasks in Home Assistant [RogerSelwyn/MS365-ToDo](https://github.com/RogerSelwyn/MS365-ToDo) ☆`78`
- Syncs entities to openHASP wall panels [HASwitchPlate/openHASP-custom-component](https://github.com/HASwitchPlate/openHASP-custom-component) ☆`72`
- Detects an active Zoom call [raman325/ha-zoom-automation](https://github.com/raman325/ha-zoom-automation) ☆`67`
- Discord online state and the game being played [LordBoos/discord_game](https://github.com/LordBoos/discord_game) ☆`65`
- Syncs a Grocy shopping list with to-do lists [Anrolosia/Shopping-List-with-Grocy](https://github.com/Anrolosia/Shopping-List-with-Grocy) ☆`63`
- Hive devices, in place of the built-in integration [Pyhass/Hive-Custom-Component](https://github.com/Pyhass/Hive-Custom-Component) ☆`46`
- Virtual switches that reset after a delay [twrecked/hass-momentary](https://github.com/twrecked/hass-momentary) ☆`48`
- Visible satellite passes from N2YO [djtimca/hasatellitetracker](https://github.com/djtimca/hasatellitetracker) ☆`45`
- JDownloader status, speed, and new links [doudz/homeassistant-myjdownloader](https://github.com/doudz/homeassistant-myjdownloader) ☆`43`
- Xiaomi cloud location, ring, and clipboard [fineemb/xiaomi-cloud](https://github.com/fineemb/xiaomi-cloud) ☆`55`
- Configuration editor, author recommends file-shell [junkfix/config-editor](https://github.com/junkfix/config-editor) ☆`57`
- Nginx Proxy Manager host switches [InTheDaylight14/nginx-proxy-manager-switches](https://github.com/InTheDaylight14/nginx-proxy-manager-switches) ☆`37`
- Sinope MiWi devices on a GT125 through Neviweb [claudegel/sinope-1](https://github.com/claudegel/sinope-1) ☆`36`
- Teams availability of the signed-in user [geoffreylagaisse/Hass-Microsoft-Graph](https://github.com/geoffreylagaisse/Hass-Microsoft-Graph) ☆`34`
- Sensor whose state follows a time schedule [aneeshd/schedule_state](https://github.com/aneeshd/schedule_state) ☆`52`
- Binary sensor that follows today's time ranges [amitfin/daily_schedule](https://github.com/amitfin/daily_schedule) ☆`32`
- 1-Wire sensors on the system bus, dropped in 2022.6 [thecode/ha-onewire-sysbus](https://github.com/thecode/ha-onewire-sysbus) ☆`30`
- Weenect GPS tracker location [eifinger/hass-weenect](https://github.com/eifinger/hass-weenect) ☆`30`
- Italian earthquake reports from INGV [caiosweet/Home-Assistant-custom-components-INGV](https://github.com/caiosweet/Home-Assistant-custom-components-INGV) ☆`30`
- Victor Smart-Kill mouse and rat traps [toreamun/victorsmartkill-homeassistant](https://github.com/toreamun/victorsmartkill-homeassistant) ☆`24`
- Deletes old Home Assistant backups [tmonck/clean_up_snapshots](https://github.com/tmonck/clean_up_snapshots) ☆`23`
- Folding@home client status [eifinger/hass-foldingathomecontrol](https://github.com/eifinger/hass-foldingathomecontrol) ☆`22`
- Microsoft 365 Teams in Home Assistant [RogerSelwyn/MS365-Teams](https://github.com/RogerSelwyn/MS365-Teams) ☆`23`
- D-Link motion and leak sensors over local HNAP [postlund/dlink_hnap](https://github.com/postlund/dlink_hnap) ☆`44`
- Sinope MiWi devices on a local GT125 [claudegel/sinope-gt125](https://github.com/claudegel/sinope-gt125) ☆`18`
- Next five rocket launches [djtimca/harocketlaunchlive](https://github.com/djtimca/harocketlaunchlive) ☆`18`
- Steam wishlist games that are on sale [boralyl/steam-wishlist](https://github.com/boralyl/steam-wishlist) ☆`37`
- Weekly offers from a local REWE store [FaserF/ha-rewe](https://github.com/FaserF/ha-rewe) ☆`16`
- NSW RFS [exxamalte/home-assistant-custom-components-nsw-rural-fire-service-fire-danger](https://github.com/exxamalte/home-assistant-custom-components-nsw-rural-fire-service-fire-danger) ☆`16`
- Game events from Overwolf [lociii/homeassistant-overwolf-status](https://github.com/lociii/homeassistant-overwolf-status) ☆`16`
- Hekr devices [alryaz/hass-hekr-component](https://github.com/alryaz/hass-hekr-component) ☆`36`
- SST Cloud devices, development stopped [sergeylysov/sst_cloud](https://github.com/sergeylysov/sst_cloud) ☆`34`
- Sends a webhook from an automation [HCookie/Webhook-Service-home-assistant](https://github.com/HCookie/Webhook-Service-home-assistant) ☆`25`
- A new dad joke every minute [LaggAt/ha-jokes](https://github.com/LaggAt/ha-jokes) ☆`23`
- Counter-Strike game state events [lociii/homeassistant-csgo](https://github.com/lociii/homeassistant-csgo) ☆`22`
- Alternative speed in qBittorrent [JurajNyiri/HomeAssistant-qBitTorrentAlternativeSpeed](https://github.com/JurajNyiri/HomeAssistant-qBitTorrentAlternativeSpeed) ☆`16`
- Nintendo wishlist games that are on sale [custom-components/sensor.nintendo_wishlist](https://github.com/custom-components/sensor.nintendo_wishlist) ☆`19`

<a id="integrations--pets"></a>
**Pets**

- Pet feeders, fountains, and a smart litter box [jjjonesjr33/petlibro](https://github.com/jjjonesjr33/petlibro) ☆`403`
- PetKit feeders, fountains, and litter boxes [RobertD502/home-assistant-petkit](https://github.com/RobertD502/home-assistant-petkit) ☆`359`
- PetSafe feeders and ScoopFree litter boxes [dcmeglio/homeassistant-petsafe](https://github.com/dcmeglio/homeassistant-petsafe) ☆`43`
- Sure Petcare flaps and pet location [benleb/sureha](https://github.com/benleb/sureha) ☆`37`
- Local Neptune Apex aquarium controller [itchannel/apex-ha](https://github.com/itchannel/apex-ha) ☆`34`

<a id="integrations--presence"></a>
**Presence**

- Room from BLE proxies and Shelly devices [agittins/bermuda](https://github.com/agittins/bermuda) ☆`2,220`
- ESP32 nodes for indoor positioning [ESPresense/ESPresense](https://github.com/ESPresense/ESPresense) ☆`1,609`
- Replays lights and covers from past days [slashback100/presence_simulation](https://github.com/slashback100/presence_simulation) ☆`1,108`
- Apple device tracker from iCloud and the app [gcobb321/icloud3](https://github.com/gcobb321/icloud3) ☆`972`
- Detects iPhones on the LAN, even in deep sleep [mudape/iphonedetect](https://github.com/mudape/iphonedetect) ☆`669`
- Tracks room presence and runs lights, climate, and media [jseidl/magic-areas](https://github.com/jseidl/magic-areas) ☆`535`
- Address and place from a device tracker [custom-components/places](https://github.com/custom-components/places) ☆`225`
- TryFi collar location, walk, and battery [sbabcock23/hass-tryfi](https://github.com/sbabcock23/hass-tryfi) ☆`84`
- Devices seen by a ZTE router [juacas/zte_tracker](https://github.com/juacas/zte_tracker) ☆`44`
- Pure Python ARP scan of LAN devices [cyberjunky/home-assistant-arpscan_tracker](https://github.com/cyberjunky/home-assistant-arpscan_tracker) ☆`41`
- Turns room areas into presence automations [c-st/auto_areas](https://github.com/c-st/auto_areas) ☆`33`
- Street address for a device tracker [gregoryduckworth/GoogleGeocode-HASS](https://github.com/gregoryduckworth/GoogleGeocode-HASS) ☆`23`

<a id="integrations--security"></a>
**Security**

- Builds an alarm from sensors, codes, and areas [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo) ☆`2,407`
- Nest Protect smoke, heat, CO, occupancy, and Yale locks [iMicknl/ha-nest-protect](https://github.com/iMicknl/ha-nest-protect) ☆`506`
- PIN codes for Z-Wave, Zigbee, Schlage, and Akuvox [FutureTense/keymaster](https://github.com/FutureTense/keymaster) ☆`357`
- Israeli Home Front Command alerts and a map [amitfin/oref_alert](https://github.com/amitfin/oref_alert) ☆`214`
- Unofficial Alarm.com alarm, locks, lights, and cameras [pyalarmdotcom/alarmdotcom](https://github.com/pyalarmdotcom/alarmdotcom) ☆`170`
- Verisure alarms, locks, and cameras [guerrerotook/securitas-direct-new-api](https://github.com/guerrerotook/securitas-direct-new-api) ☆`140`
- Local Visonic PowerMax and PowerMaster panels [davesmeghead/visonic](https://github.com/davesmeghead/visonic) ☆`112`
- Local Jablotron 100+ panels over USB [kukulich/home-assistant-jablotron100](https://github.com/kukulich/home-assistant-jablotron100) ☆`105`
- Sector Alarm panels, locks, plugs, and sensors [gjohansson-ST/sector](https://github.com/gjohansson-ST/sector) ☆`63`
- Dutch P2000 emergency pages, filtered [cyberjunky/home-assistant-p2000](https://github.com/cyberjunky/home-assistant-p2000) ☆`65`
- US police, fire, or medical alarm via Noonlight [konnected-io/noonlight-hass](https://github.com/konnected-io/noonlight-hass) ☆`78`
- Interlogix ZeroWire, xGen, and Hills ComNav panels [caronc/ha-ultrasync](https://github.com/caronc/ha-ultrasync) ☆`42`
- PIK intercom video and door unlock [alryaz/hass-pik-intercom](https://github.com/alryaz/hass-pik-intercom) ☆`63`
- Comelit SimpleHome and Vedo systems [gicamm/homeassistant-comelit](https://github.com/gicamm/homeassistant-comelit) ☆`33`
- Jablotron alarm sections through the cloud [Pigotka/ha-cc-jablotron-cloud](https://github.com/Pigotka/ha-cc-jablotron-cloud) ☆`29`
- Elro Connects K1 alarms, sensors, and sockets [jbouwh/ha-elro-connects](https://github.com/jbouwh/ha-elro-connects) ☆`18`

<a id="integrations--servers"></a>
**Servers**

- Proxmox nodes, guests, and storage, beyond core [dougiteixeira/proxmoxve](https://github.com/dougiteixeira/proxmoxve) ☆`1,010`
- TrueNAS system, disks, pools, and datasets [tomaae/homeassistant-truenas](https://github.com/tomaae/homeassistant-truenas) ☆`388`
- Unraid system, VMs, and containers via GraphQL [tinkerologie/ha-unraid](https://github.com/tinkerologie/ha-unraid) ☆`268`

<a id="integrations--solar"></a>
**Solar**

- Anker Solix batteries and inverters via the Anker cloud [thomluther/ha-anker-solix](https://github.com/thomluther/ha-anker-solix) ☆`1,152`
- Controls local evcc solar charging for an EV [marq24/ha-evcc](https://github.com/marq24/ha-evcc) ☆`1,069`
- Huawei solar inverters over Modbus [wlcrs/huawei_solar](https://github.com/wlcrs/huawei_solar) ☆`960`
- Solarman stick loggers over Modbus TCP [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman) ☆`567`
- Local Modbus for SolaX, Solis, Growatt, and Sofar [wills106/homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus) ☆`541`
- Solcast PV forecast, with shading dampening [BJReplay/ha-solcast-solar](https://github.com/BJReplay/ha-solcast-solar) ☆`489`
- Reads one SolarEdge inverter over Modbus [binsentsu/home-assistant-solaredge-modbus](https://github.com/binsentsu/home-assistant-solaredge-modbus) ☆`425`
- Local FoxESS H-series inverters and derivatives, no cloud [nathanmarlor/foxess_modbus](https://github.com/nathanmarlor/foxess_modbus) ☆`360`
- Hoymiles inverters over Wi-Fi [suaveolent/ha-hoymiles-wifi](https://github.com/suaveolent/ha-hoymiles-wifi) ☆`367`
- SolarEdge inverters, meters, and batteries [WillCodeForCats/solaredge-modbus-multi](https://github.com/WillCodeForCats/solaredge-modbus-multi) ☆`347`
- Solis inverters via the unstable SolisCloud API [hultenvp/solis-sensor](https://github.com/hultenvp/solis-sensor) ☆`335`
- Switches loads when solar production has spare power [jmcollin78/solar_optimizer](https://github.com/jmcollin78/solar_optimizer) ☆`251`
- GoodWe EMS and Eco charge modes [mletenay/home-assistant-goodwe-inverter](https://github.com/mletenay/home-assistant-goodwe-inverter) ☆`252`
- Huawei FusionSolar plants via kiosk or OpenAPI [tijsverkoyen/HomeAssistant-FusionSolar](https://github.com/tijsverkoyen/HomeAssistant-FusionSolar) ☆`244`
- FoxESS inverters through the FoxESS cloud API [macxq/foxess-ha](https://github.com/macxq/foxess-ha) ☆`227`
- Zonneplan solar, battery, charger, and prices [fsaris/home-assistant-zonneplan-one](https://github.com/fsaris/home-assistant-zonneplan-one) ☆`201`
- GoodWe SEMS+ cloud data and inverter controls [TimSoethout/goodwe-sems-home-assistant](https://github.com/TimSoethout/goodwe-sems-home-assistant) ☆`148`
- Reads RCT Power inverters [weltenwort/home-assistant-rct-power-integration](https://github.com/weltenwort/home-assistant-rct-power-integration) ☆`114`
- SunSpec inverters and meters over Modbus [CJNE/ha-sunspec](https://github.com/CJNE/ha-sunspec) ☆`89`
- Reads an Omnik inverter on the LAN [robbinjanssen/home-assistant-omnik-inverter](https://github.com/robbinjanssen/home-assistant-omnik-inverter) ☆`70`
- Hourly net billing for Spanish solar exports [miguelangellv/ha-balance-neto](https://github.com/miguelangellv/ha-balance-neto) ☆`67`
- Spanish Octopus bills and the Solar Wallet [miguelangellv/ha-octopus-spain](https://github.com/miguelangellv/ha-octopus-spain) ☆`59`
- Local SAJ R5, Sununo, Suntrio, and Zonneplan [wimb0/home-assistant-saj-r5-modbus](https://github.com/wimb0/home-assistant-saj-r5-modbus) ☆`57`
- Resol KM and DL solar controllers over VBus [dm82m/hass-Deltasol-KM2](https://github.com/dm82m/hass-Deltasol-KM2) ☆`43`
- Gas, power, and solar from a rooted Toon [cyberjunky/home-assistant-toon_smartmeter](https://github.com/cyberjunky/home-assistant-toon_smartmeter) ☆`39`
- ABB, Power-One, and FIMER inverters [alexdelprete/ha-abb-powerone-pvi-sunspec](https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec) ☆`28`
- SAJ eSolar portal, most accounts moved to Elekeeper [djansen1987/SAJeSolar](https://github.com/djansen1987/SAJeSolar) ☆`42`
- Fronius Solar.web for an inverter on another network [drc38/Fronius_solarweb](https://github.com/drc38/Fronius_solarweb) ☆`17`

<a id="integrations--tariffs"></a>
**Tariffs**

- UK Octopus electricity and gas tariffs [BottlecapDave/HomeAssistant-OctopusEnergy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy) ☆`1,070`
- Nordic, Baltic, and part of Western Europe spot prices [custom-components/nordpool](https://github.com/custom-components/nordpool) ☆`583`
- Electricity prices from the EPEX Spot exchange [mampfes/ha_epex_spot](https://github.com/mampfes/ha_epex_spot) ☆`327`
- Fetches spot prices from Energi Data Service [MTrab/energidataservice](https://github.com/MTrab/energidataservice) ☆`288`
- Day-ahead prices for European countries from ENTSO-E [JaccoR/hass-entso-e](https://github.com/JaccoR/hass-entso-e) ☆`283`
- Cost sensors from a price and a power sensor [martinarva/dynamic_energy_cost](https://github.com/martinarva/dynamic_energy_cost) ☆`209`
- Spain and Portugal day-ahead prices from OMIE [luuuis/hass_omie](https://github.com/luuuis/hass_omie) ☆`83`
- Get usage data and prices from Greenely [linsvensson/sensor.greenely](https://github.com/linsvensson/sensor.greenely) ☆`57`
- Portuguese electricity tariffs and a cost estimate [dgomes/ha_erse](https://github.com/dgomes/ha_erse) ☆`58`
- Score how energy is utilized based on price point [knudsvik/EnergyScore](https://github.com/knudsvik/EnergyScore) ☆`40`
- Spain hourly PVPC prices, ahead of core HA [azogue/ha-pvpc-custom](https://github.com/azogue/ha-pvpc-custom) ☆`36`
- CEZ HDO low and high tariff schedule [Cmajda/ha_cez_distribuce](https://github.com/Cmajda/ha_cez_distribuce) ☆`38`
- Norwegian grid-tariff steps from a whole-home meter [epaulsen/energytariff](https://github.com/epaulsen/energytariff) ☆`36`
- Utility rates from OpenEI [firstof9/ha-openei](https://github.com/firstof9/ha-openei) ☆`17`
- TotalEnergies Key Atome Linky consumption [jugla/keyatome](https://github.com/jugla/keyatome) ☆`32`

<a id="integrations--transport"></a>
**Transport**

- Stockholm SL and Swedish departures via Resrobot [hasl-sensor/integration](https://github.com/hasl-sensor/integration) ☆`53`
- Victoria train, tram, and bus departures [bremor/public_transport_victoria](https://github.com/bremor/public_transport_victoria) ☆`50`
- London TfL departures and strike alerts [morosanmihail/HA-LondonTfL](https://github.com/morosanmihail/HA-LondonTfL) ☆`43`
- Upcoming departures from a Budapest BKK stop [amaximus/bkk_stop](https://github.com/amaximus/bkk_stop) ☆`43`
- Live departures from Greater Wellington stops [make-all/metlink-nz](https://github.com/make-all/metlink-nz) ☆`18`
- Ile-de-France departures and line traffic [droso-hass/idfm](https://github.com/droso-hass/idfm) ☆`32`
- Nextbike bikes in a chosen radius [syssi/nextbike](https://github.com/syssi/nextbike) ☆`26`
- Waiting time for the next two EMT Madrid buses [fermartv/emt_madrid](https://github.com/fermartv/emt_madrid) ☆`25`
- Next departures from a Swedish ResRobot stop [TekniskSupport/home-assistant-resrobot](https://github.com/TekniskSupport/home-assistant-resrobot) ☆`18`

<a id="integrations--vacuums"></a>
**Vacuums**

- Cloud replacement for vacuum robots enabling local-only operation [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) ☆`10,159`
- Dreame, MOVA, Mijia, and Trouver vacuums, cloud or local [Tasshack/dreame-vacuum](https://github.com/Tasshack/dreame-vacuum) ☆`2,380`
- Vacuum maps [PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) ☆`1,443`
- Mammotion mowers and Spino pool cleaners [mikey0000/Mammotion-HA](https://github.com/mikey0000/Mammotion-HA) ☆`569`
- Worx, Kress, and LandXcape mowers via the cloud [MTrab/landroid_cloud](https://github.com/MTrab/landroid_cloud) ☆`351`
- Bosch Indego mower, map, battery, and schedule [sander1988/Indego](https://github.com/sander1988/Indego) ☆`105`
- Neatsvor, Tesvor, and other WeBack vacuums [Jezza34000/homeassistant_weback_component](https://github.com/Jezza34000/homeassistant_weback_component) ☆`38`
- Viomi SE vacuum with brush, filter, and mop life [marotoweb/home-assistant-vacuum-viomise](https://github.com/marotoweb/home-assistant-vacuum-viomise) ☆`24`

<a id="integrations--waste"></a>
**Waste**

- Pickup days from many waste collectors [mampfes/hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) ☆`2,373`
- UK council bin days, including sites with no API [robbrad/UKBinCollectionData](https://github.com/robbrad/UKBinCollectionData) ☆`378`
- Dutch and Belgian waste sensors and a calendar [pippyn/Home-Assistant-Sensor-Afvalbeheer](https://github.com/pippyn/Home-Assistant-Sensor-Afvalbeheer) ☆`386`
- Dutch waste pickup dates for many collectors [xirixiz/homeassistant-afvalwijzer](https://github.com/xirixiz/homeassistant-afvalwijzer) ☆`257`
- Dutch bin days, including Diftar and cleaning [heyajohnny/afvalinfo](https://github.com/heyajohnny/afvalinfo) ☆`119`
- Belgian bin and recycling park days from RecycleApp [olibos/HomeAssistant-RecycleApp](https://github.com/olibos/HomeAssistant-RecycleApp) ☆`64`
- MOHU Budapest bin days, including green waste [amaximus/fkf-garbage-collection](https://github.com/amaximus/fkf-garbage-collection) ☆`27`
- HVC Groep bin days in parts of the Netherlands [cyberjunky/home-assistant-hvcgroep](https://github.com/cyberjunky/home-assistant-hvcgroep) ☆`23`
- Next date for each Hamburg bin type [custom-components/sensor.stadtreinigung_hamburg](https://github.com/custom-components/sensor.stadtreinigung_hamburg) ☆`31`

<a id="integrations--water"></a>
**Water**

- Waters what sun, heat, and wind took from the soil [altmenorg/HAsmartirrigation](https://github.com/altmenorg/HAsmartirrigation) ☆`578`
- Zone schedules, sequences, and sun-based watering [rgc99/irrigation_unlimited](https://github.com/rgc99/irrigation_unlimited) ☆`471`
- Orbit B-Hyve hose timers and sprinkler controllers [sebr/bhyve-home-assistant](https://github.com/sebr/bhyve-home-assistant) ☆`338`
- Gardena Smart System via the cloud gateway [py-smart-gardena/hass-gardena-smart-system](https://github.com/py-smart-gardena/hass-gardena-smart-system) ☆`322`
- OpenSprinkler stations, programs, and rain delay [vinteo/hass-opensprinkler](https://github.com/vinteo/hass-opensprinkler) ☆`265`
- Timed or volume watering with rain and eco cycles [petergridge/Irrigation-V5](https://github.com/petergridge/Irrigation-V5) ☆`117`
- Maytronics Dolphin pool robots via MyDolphin Plus [sh00t2kill/dolphin-robot](https://github.com/sh00t2kill/dolphin-robot) ☆`83`
- Mixergy tank charge, temperatures, and boost [tomasmcguinness/homeassistant-mixergy](https://github.com/tomasmcguinness/homeassistant-mixergy) ☆`42`
- German river gauges from the state portals [stephan192/hochwasserportal](https://github.com/stephan192/hochwasserportal) ☆`38`
- Pool Math chlorine, pH, and alkalinity [rsnodgrass/hass-poolmath](https://github.com/rsnodgrass/hass-poolmath) ☆`45`

<a id="integrations--weather"></a>
**Weather**

- Dew point, heat index, and feels-like temperatures [dolezsa/thermal_comfort](https://github.com/dolezsa/thermal_comfort) ☆`943`
- Replacement for the default Dark Sky integration [Pirate-Weather/pirate-weather-ha](https://github.com/Pirate-Weather/pirate-weather-ha) ☆`586`
- Weather Underground station and forecast [cytech/Home-Assistant-wundergroundpws](https://github.com/cytech/Home-Assistant-wundergroundpws) ☆`371`
- German DWD forecast, radar, pollen, and warnings [FL550/dwd_weather](https://github.com/FL550/dwd_weather) ☆`385`
- Nearby lightning strikes from Blitzortung [mrk-its/homeassistant-blitzortung](https://github.com/mrk-its/homeassistant-blitzortung) ☆`362`
- Australian Bureau of Meteorology weather [bremor/bureau_of_meteorology](https://github.com/bremor/bureau_of_meteorology) ☆`328`
- Yandex weather forecast and sensors [IATkachenko/HA-YandexWeather](https://github.com/IATkachenko/HA-YandexWeather) ☆`225`
- US National Weather Service alerts [finity69x2/nws_alerts](https://github.com/finity69x2/nws_alerts) ☆`183`
- KNMI weather for the Netherlands via Weerlive [golles/ha-knmi](https://github.com/golles/ha-knmi) ☆`168`
- US alerts from alerts.weather.gov [custom-components/weatheralerts](https://github.com/custom-components/weatheralerts) ☆`162`
- Astronomy conditions from Met.no and Open-Meteo [mawinkler/astroweather](https://github.com/mawinkler/astroweather) ☆`162`
- Caiyun forecast and the rest of its weather data [fineemb/Colorfulclouds-weather](https://github.com/fineemb/Colorfulclouds-weather) ☆`157`
- Gismeteo forecast and sensors [Limych/ha-gismeteo](https://github.com/Limych/ha-gismeteo) ☆`164`
- DWD station measurements and forecasts [hg1337/homeassistant-dwd](https://github.com/hg1337/homeassistant-dwd) ☆`138`
- Feels-like temperature from temp, humidity, and wind [Limych/ha-apparent-temperature](https://github.com/Limych/ha-apparent-temperature) ☆`126`
- OpenWeatherMap history, forecast, and observations [petergridge/openweathermaphistory](https://github.com/petergridge/openweathermaphistory) ☆`78`
- Dutch rain from Buienalarm and Buienradar [aex351/home-assistant-neerslag-app](https://github.com/aex351/home-assistant-neerslag-app) ☆`90`
- Says if the coming weather suits a car wash [Limych/ha-car_wash](https://github.com/Limych/ha-car_wash) ☆`92`
- Italian civil protection alerts [caiosweet/Home-Assistant-custom-components-DPC-Alert](https://github.com/caiosweet/Home-Assistant-custom-components-DPC-Alert) ☆`64`
- Israel Meteorological Service forecast and alerts [GuyKh/ims-custom-component](https://github.com/GuyKh/ims-custom-component) ☆`61`
- Ambient Weather stations on the local network [tlskinneriv/awnet_local](https://github.com/tlskinneriv/awnet_local) ☆`42`
- Nearest Narodmon sensors of a chosen type [Limych/ha-narodmon](https://github.com/Limych/ha-narodmon) ☆`41`
- Forecast for a chosen Galician municipality [Danieldiazi/homeassistant-meteogalicia](https://github.com/Danieldiazi/homeassistant-meteogalicia) ☆`22`
- Reads a weather station clientraw.txt file [pilotak/homeassistant-clientraw](https://github.com/pilotak/homeassistant-clientraw) ☆`19`
- Polish weather warnings [PiotrMachowski/Home-Assistant-custom-components-Burze.dzis.net](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Burze.dzis.net) ☆`42`
- Says if the forecast calls for a tire change [Limych/ha-snowtire](https://github.com/Limych/ha-snowtire) ☆`37`
- Storm alerts on antistorm.eu [PiotrMachowski/Home-Assistant-custom-components-Antistorm](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Antistorm) ☆`17`
## Tools

- Local home automation that keeps control and privacy first [home-assistant/core](https://github.com/home-assistant/core) ☆`93,001`
- Configures and automates from Claude, ChatGPT, and others [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ☆`8,490`
- Visual editor for ESPHome, e-paper, and HTTP displays [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) ☆`1,180`
- Flashes ESP devices from the browser [esphome/esp-web-tools](https://github.com/esphome/esp-web-tools) ☆`711`
- Reports missing entities and actions in YAML config [dummylabs/thewatchman](https://github.com/dummylabs/thewatchman) ☆`713`
- Backups that exclude items, expire, and use generations [jcwillox/hass-auto-backup](https://github.com/jcwillox/hass-auto-backup) ☆`469`
- Edits configuration files in the browser [danielperna84/hass-configurator](https://github.com/danielperna84/hass-configurator) ☆`338`
- Docker container status, start, stop, pause, and restart [philhawthorne/ha-dockermon](https://github.com/philhawthorne/ha-dockermon) ☆`287`
- Explores the recorder database from Python notebooks [robmarkcole/HASS-data-detective](https://github.com/robmarkcole/HASS-data-detective) ☆`208`
## Voice

- Local voice satellite on an old Echo, Alexa removed [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) ☆`2,565`
- Local voice assistant for old Echo devices [wilbowes/EchoMuse](https://github.com/wilbowes/EchoMuse) ☆`1,715`
- OpenAI agent that calls services [jekalmin/extended_openai_conversation](https://github.com/jekalmin/extended_openai_conversation) ☆`1,465`
- Linux firmware that replaces Alexa on Echo devices [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) ☆`1,254`
- ESPHome firmware for the Voice Preview Edition [esphome/home-assistant-voice-pe](https://github.com/esphome/home-assistant-voice-pe) ☆`794`
- Suggests automations for new devices with AI [ITSpecialist111/ai_automation_suggester](https://github.com/ITSpecialist111/ai_automation_suggester) ☆`817`
- Speech from Microsoft Edge, no API key [hasscc/hass-edge-tts](https://github.com/hasscc/hass-edge-tts) ☆`490`
- Wyoming server for speech to text [OHF-Voice/wyoming-faster-whisper](https://github.com/OHF-Voice/wyoming-faster-whisper) ☆`428`
- Wyoming protocol server for Piper text to speech system [OHF-Voice/wyoming-piper](https://github.com/OHF-Voice/wyoming-piper) ☆`237`
- Controls devices from Tmall Genie, Xiaoai, and Xiaodu speakers [Blear/HassLife](https://github.com/Blear/HassLife) ☆`222`
- Wyoming server for wake word detection [rhasspy/wyoming-openwakeword](https://github.com/rhasspy/wyoming-openwakeword) ☆`209`
- Reads text aloud through a local RHVoice server [definitio/ha-rhvoice](https://github.com/definitio/ha-rhvoice) ☆`54`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Local home automation that keeps control and privacy first [home-assistant/core](https://github.com/home-assistant/core) ☆`93,001`
1. NVR with realtime local object detection for IP cameras [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ☆`38,740`
1. Local firmware for ESP8266 and ESP32 devices [arendst/Tasmota](https://github.com/arendst/Tasmota) ☆`25,089`
1. Official Xiaomi Home devices [XiaoMi/ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home) ☆`22,461`
1. Bridges Zigbee devices to MQTT, with no vendor hub [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) ☆`15,941`
1. Low-latency camera streaming gateway [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) ☆`14,952`
1. Controls ESP32, ESP8266, BK72xx, and RP2040 from config files [esphome/esphome](https://github.com/esphome/esphome) ☆`12,316`
1. Cloud replacement for vacuum robots enabling local-only operation [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) ☆`10,159`
1. Wi-Fi motion sensing for ESP32 [francescopace/espectre](https://github.com/francescopace/espectre) ☆`10,011`
1. Configures and automates from Claude, ChatGPT, and others [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ☆`8,490`
1. Installs, updates, and finds custom integrations [hacs/integration](https://github.com/hacs/integration) ☆`7,905`
1. NVR that streams cameras to HomeKit, Google Home, and Alexa [koush/scrypted](https://github.com/koush/scrypted) ☆`6,343`
1. Xiaomi devices over Wi-Fi, BLE, and Zigbee [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) ☆`6,313`
1. Live Bear Stone Smart Home configuration to browse [CCOSTAN/Home-AssistantConfig](https://github.com/CCOSTAN/Home-AssistantConfig) ☆`5,350`
1. Card collection you edit without writing YAML [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) ☆`5,334`
1. Cards with pop-ups and a module store [Clooos/Bubble-Card](https://github.com/Clooos/Bubble-Card) ☆`4,806`
1. MQTT gateway for 433MHz, IR, and BLE [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) ☆`4,139`
1. Home Assistant Companion for Android [home-assistant/android](https://github.com/home-assistant/android) ☆`4,128`
1. Local Tuya switches, lights, covers, fans, and climate [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) ☆`4,058`
1. Line graph and the current value of a sensor [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card) ☆`3,925`
1. Local Tuya devices over Wi-Fi, without the cloud [make-all/tuya-local](https://github.com/make-all/tuya-local) ☆`3,898`
1. Adjusts light brightness and color from the sun [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) ☆`3,635`
1. Library manager for music and speakers [music-assistant/server](https://github.com/music-assistant/server) ☆`3,479`
1. Android kiosk with voice, music, and a photo screen [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite) ☆`3,462`
1. Sonoff eWeLink devices over LAN or the cloud [AlexxIT/SonoffLAN](https://github.com/AlexxIT/SonoffLAN) ☆`3,376`
1. Custom dashboard, now continued in a fork [matt8707/ha-fusion](https://github.com/matt8707/ha-fusion) ☆`3,027`
1. Controls climate, media players, fans, and lights over infrared [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) ☆`2,888`
1. Local control for Xiaomi and Aqara gateways [AlexxIT/XiaomiGateway3](https://github.com/AlexxIT/XiaomiGateway3) ☆`2,822`
1. Finds broken automations, devices, and entities [frenck/spook](https://github.com/frenck/spook) ☆`2,725`
1. Repository of extra add-ons from one maintainer [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) ☆`2,690`
1. Local voice satellite on an old Echo, Alexa removed [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) ☆`2,565`
1. Bambu Lab printers via the cloud or LAN [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) ☆`2,547`
1. Button for any entity, with its own actions [custom-cards/button-card](https://github.com/custom-cards/button-card) ☆`2,546`
1. Home Assistant for Apple platforms [home-assistant/iOS](https://github.com/home-assistant/iOS) ☆`2,449`
1. Builds an alarm from sensors, codes, and areas [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo) ☆`2,407`
1. Dreame, MOVA, Mijia, and Trouver vacuums, cloud or local [Tasshack/dreame-vacuum](https://github.com/Tasshack/dreame-vacuum) ☆`2,380`
1. Pickup days from many waste collectors [mampfes/hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) ☆`2,373`
1. The official Apps repository for Home Assistant [home-assistant/apps](https://github.com/home-assistant/apps) ☆`2,294`
1. BLE monitor for passive BLE sensors [custom-components/ble_monitor](https://github.com/custom-components/ble_monitor) ☆`2,259`
1. Real-time camera streams over WebRTC [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) ☆`2,235`
1. Room from BLE proxies and Shelly devices [agittins/bermuda](https://github.com/agittins/bermuda) ☆`2,220`
1. Theme of cards and chips [UI-Lovelace-Minimalist/UI](https://github.com/UI-Lovelace-Minimalist/UI) ☆`2,107`
1. Adds Tapo cameras, doorbells, and chimes [JurajNyiri/HomeAssistant-Tapo-Control](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control) ☆`2,103`
1. Auto-built dashboard; new work is elsewhere [dwainscheeren/dwains-lovelace-dashboard](https://github.com/dwainscheeren/dwains-lovelace-dashboard) ☆`2,093`
1. Official Zigbee2MQTT Home Assistant add-on [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) ☆`2,057`
1. Yandex speakers, local or cloud by model [AlexxIT/YandexStation](https://github.com/AlexxIT/YandexStation) ☆`2,051`
1. Modular config tested nightly on stable, beta, and dev [frenck/home-assistant-config](https://github.com/frenck/home-assistant-config) ☆`2,046`
1. Amazon Echo control through the unofficial API [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) ☆`2,021`
1. Controls Midea M-Smart appliances over the LAN [wuwentao/midea_ac_lan](https://github.com/wuwentao/midea_ac_lan) ☆`1,982`
1. Personal config with documented automations [basnijholt/home-assistant-config](https://github.com/basnijholt/home-assistant-config) ☆`1,981`
1. Controls map-based robot vacuums [PiotrMachowski/lovelace-xiaomi-vacuum-map-card](https://github.com/PiotrMachowski/lovelace-xiaomi-vacuum-map-card) ☆`1,968`
1. Personal config built around presence detection [arsaboo/homeassistant-config](https://github.com/arsaboo/homeassistant-config) ☆`1,963`
1. Charts entity history with ApexCharts on Lovelace [RomRider/apexcharts-card](https://github.com/RomRider/apexcharts-card) ☆`1,937`
1. Controls Samsung appliances over the LAN, with no cloud [mbillow/localthings](https://github.com/mbillow/localthings) ☆`1,902`
1. Applies CSS to cards and other frontend parts [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) ☆`1,881`
1. Browser as a player, camera, and dashboard [thomasloven/hass-browser_mod](https://github.com/thomasloven/hass-browser_mod) ☆`1,869`
1. Fills cards with entities that match a filter [thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities) ☆`1,852`
1. Minimalistic media card for Home Assistant Lovelace UI [kalkih/mini-media-player](https://github.com/kalkih/mini-media-player) ☆`1,739`
1. Touch panel kiosk for a Linux device [leukipp/touchkio](https://github.com/leukipp/touchkio) ☆`1,732`
1. Community app repository, added by default [hassio-addons/repository](https://github.com/hassio-addons/repository) ☆`1,731`
1. Local voice assistant for old Echo devices [wilbowes/EchoMuse](https://github.com/wilbowes/EchoMuse) ☆`1,715`
1. Estimates power and energy without a plug [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) ☆`1,683`
1. Control devices by mapping them onto an SVG [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) ☆`1,678`
1. TRV using a room sensor, with open-window shutoff [KartoffelToby/better_thermostat](https://github.com/KartoffelToby/better_thermostat) ☆`1,624`
1. ESP32 nodes for indoor positioning [ESPresense/ESPresense](https://github.com/ESPresense/ESPresense) ☆`1,609`
1. Cloudflare tunnel for remote access, no open ports [homeassistant-apps/app-cloudflared](https://github.com/homeassistant-apps/app-cloudflared) ☆`1,604`
1. Detects cycles, names the program, and estimates time left [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) ☆`1,574`
1. Asks a vision model about cameras, images, and video [valentinfrlch/ha-llmvision](https://github.com/valentinfrlch/ha-llmvision) ☆`1,547`
1. Personal config with 500+ automations [geekofweek/homeassistant](https://github.com/geekofweek/homeassistant) ☆`1,493`
1. Importable automation blueprints, maintained as a set [EPMatt/awesome-ha-blueprints](https://github.com/EPMatt/awesome-ha-blueprints) ☆`1,490`
1. OpenAI agent that calls services [jekalmin/extended_openai_conversation](https://github.com/jekalmin/extended_openai_conversation) ☆`1,465`
1. 3D floor plan you draw and control [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) ☆`1,457`
1. UI and API to train and run facial recognition [jakowenko/double-take](https://github.com/jakowenko/double-take) ☆`1,450`
1. Vacuum maps [PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) ☆`1,443`
1. Calendar card with four layouts and a visual editor [alexpfau/calendar-card-pro](https://github.com/alexpfau/calendar-card-pro) ☆`1,430`
1. Personal mobile-first dashboard, shared as-is [Clooos/Home-Assistant-Mobile-First](https://github.com/Clooos/Home-Assistant-Mobile-First) ☆`1,398`
1. Frigate sensors, cameras, and media browser [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) ☆`1,341`
1. Virtual thermostat for windows, motion, and presence [jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat) ☆`1,338`
1. LG ThinQ air, laundry, and kitchen devices [ollo69/ha-smartthinq-sensors](https://github.com/ollo69/ha-smartthinq-sensors) ☆`1,334`
1. Links multiple home-assistant instances [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) ☆`1,303`
1. Shows the battery level of devices [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) ☆`1,300`
1. Edits device schedules for the scheduler component [nielsfaber/scheduler-card](https://github.com/nielsfaber/scheduler-card) ☆`1,298`
1. Reads a meter pulse LED with an ESPHome sensor [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) ☆`1,286`
1. Connects Haier smart-home devices [banto6/haier](https://github.com/banto6/haier) ☆`1,284`
1. Shows and controls a robot vacuum [denysdovhan/vacuum-card](https://github.com/denysdovhan/vacuum-card) ☆`1,281`
1. Controls how cards are placed on a view [thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card) ☆`1,269`
1. Linux firmware that replaces Alexa on Echo devices [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) ☆`1,254`
1. Tracks battery type, last replacement, and low level [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) ☆`1,247`
1. Live camera view, with clips and snapshots [dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card) ☆`1,243`
1. Power flow card, extended from the official one [flixlix/power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus) ☆`1,234`
1. OpenID Connect authentication provider [christiaangoossens/hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth) ☆`1,207`
1. Python automations, with state bound to variables [custom-components/pyscript](https://github.com/custom-components/pyscript) ☆`1,205`
1. Visual editor for ESPHome, e-paper, and HTTP displays [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) ☆`1,180`
1. Anker Solix batteries and inverters via the Anker cloud [thomluther/ha-anker-solix](https://github.com/thomluther/ha-anker-solix) ☆`1,152`
1. Brand icons you call with the phu: prefix [elax46/custom-brand-icons](https://github.com/elax46/custom-brand-icons) ☆`1,137`
1. Remotes drawn to look like the physical ones [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote) ☆`1,129`
1. Frosted glass theme in light or dark [wessamlauf/homeassistant-frosted-glass-themes](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) ☆`1,115`
1. Exposes Home Assistant devices to Alice and Marusia [dext0r/yandex_smart_home](https://github.com/dext0r/yandex_smart_home) ☆`1,114`
1. Replays lights and covers from past days [slashback100/presence_simulation](https://github.com/slashback100/presence_simulation) ☆`1,108`
1. Shows production, storage, and use in 2.5D [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) ☆`1,088`


---

## 🌱 50 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. Hella ONYX covers, lights, and sensors [muhlba91/onyx-homeassistant-integration](https://github.com/muhlba91/onyx-homeassistant-integration) ☆`13`
1. ESPHome lamps, CO2, particles, and miners [andrewjswan/esphome-components](https://github.com/andrewjswan/esphome-components) ☆`4`
1. XBOT scooter telemetry and settings over BLE [dzikus/esphome-xbot](https://github.com/dzikus/esphome-xbot) ☆`1`
1. Fiido ebike battery and controls over BLE [dzikus/esphome-fiido-bms](https://github.com/dzikus/esphome-fiido-bms) ☆`7`
1. Searches a Kodi library and can play the result [jtbgroup/kodi-search-card](https://github.com/jtbgroup/kodi-search-card) ☆`13`
1. JDownloader downloads, speed limit, play, and pause [Nyaran/myjdownloader-card](https://github.com/Nyaran/myjdownloader-card) ☆`14`
1. Stores entity states in QuestDB [CM000n/qss](https://github.com/CM000n/qss) ☆`12`
1. Gas, particle, touch, wind, and radiation sensors [ananyevgv/esphome-components](https://github.com/ananyevgv/esphome-components) ☆`6`
1. G90 panels sold as Golden Security, PST, and Kerui [hostcc/hass-gs-alarm](https://github.com/hostcc/hass-gs-alarm) ☆`7`
1. XY Screens and See Max projector screens and lifts [rrooggiieerr/homeassistant-xyscreens](https://github.com/rrooggiieerr/homeassistant-xyscreens) ☆`6`
1. ESP32 SIP phone with calls and optional video [n-IA-hane/esphome-voip-stack](https://github.com/n-IA-hane/esphome-voip-stack) ☆`15`
1. Shifts an ESPHome light's color with the sun [mdvorak/esphome-adaptive-lighting](https://github.com/mdvorak/esphome-adaptive-lighting) ☆`11`
1. Controls CLAGE DSX Touch through Homeserver [klacol/homeassistant-clage_homeserver](https://github.com/klacol/homeassistant-clage_homeserver) ☆`7`
1. Windcentrale turbine output and news [jobvk/Home-Assistant-Windcentrale](https://github.com/jobvk/Home-Assistant-Windcentrale) ☆`14`
1. Itho fans, MiLight, LD2410S, DCF77, and an I2C sniffer [hencou/esphome_components](https://github.com/hencou/esphome_components) ☆`1`
1. Local HIQ lights, blinds, climate, and scenes [killer0071234/ha-hiq](https://github.com/killer0071234/ha-hiq) ☆`6`
1. Shows county fire-ban status from NÉBIH [amaximus/fire_protection_hu](https://github.com/amaximus/fire_protection_hu) ☆`8`
1. Meter readings from an EMU M-Bus Center [redlukas/emu_mbus_center](https://github.com/redlukas/emu_mbus_center) ☆`5`
1. Sentiotec sauna over RS-485 [astrandb/sentio](https://github.com/astrandb/sentio) ☆`4`
1. Swedish coastal weather and sea level [astrandb/viva](https://github.com/astrandb/viva) ☆`8`
1. Wrapper around the Novafos KMD water metering data [kpoppel/homeassistant-novafos](https://github.com/kpoppel/homeassistant-novafos) ☆`14`
1. Polycom Trio 8800 state over its local API [zacs/ha-polycom_speakerphone](https://github.com/zacs/ha-polycom_speakerphone) ☆`0`
1. GCE Eco-devices RT2 meters, prices, and relays [pcourbin/ecodevices_rt2](https://github.com/pcourbin/ecodevices_rt2) ☆`11`
1. Local status of a Things Kickstarter Gateway [cyberjunky/home-assistant-ttn_gateway](https://github.com/cyberjunky/home-assistant-ttn_gateway) ☆`2`
1. ESPHome schedule whose time can change [hostcc/esphome-component-dynamic-on-time](https://github.com/hostcc/esphome-component-dynamic-on-time) ☆`9`
1. Rooted Toon boiler temperature and pressure [cyberjunky/home-assistant-toon_boilerstatus](https://github.com/cyberjunky/home-assistant-toon_boilerstatus) ☆`14`
1. Tekmar thermostats, setpoints, and snowmelt [WillCodeForCats/tekmar-482](https://github.com/WillCodeForCats/tekmar-482) ☆`11`
1. Reads an Omron blood pressure cuff over BLE [dzikus/esphome-omron](https://github.com/dzikus/esphome-omron) ☆`5`
1. Oclean brush battery, sessions, and settings [dzikus/esphome-oclean](https://github.com/dzikus/esphome-oclean) ☆`4`
1. Read-only sensors for Senertec Dachs heating units [Kleinrotti/hass-senertec](https://github.com/Kleinrotti/hass-senertec) ☆`3`
1. Som Energia price, compensation, and tariff period [hectorespert/som-energia-hass](https://github.com/hectorespert/som-energia-hass) ☆`10`
1. Clock card with the date and time in kanji [sopelj/lovelace-kanji-clock-card](https://github.com/sopelj/lovelace-kanji-clock-card) ☆`4`
1. Forecast plus warnings, tide, and swell [safepay/willyweather-forecast-home-assistant](https://github.com/safepay/willyweather-forecast-home-assistant) ☆`5`
1. Rows that allow lock, close, or arm, not the reverse [frozenwizard/onlylocklock](https://github.com/frozenwizard/onlylocklock) ☆`4`
1. AirPlay receiver on an ESP32 with a DAC [gheine/esphome-airplay](https://github.com/gheine/esphome-airplay) ☆`1`
1. Mastertherm air, ground, and water heat pumps [sHedC/homeassistant-mastertherm](https://github.com/sHedC/homeassistant-mastertherm) ☆`8`
1. Integration to provide sensors for waste collections [TomBrien/cardiffwaste-ha](https://github.com/TomBrien/cardiffwaste-ha) ☆`12`
1. Control a Libratone Zipp speaker [Chouffy/home_assistant_libratone_zipp](https://github.com/Chouffy/home_assistant_libratone_zipp) ☆`10`
1. Multiline text field stored on an entity [faeibson/lovelace-multiline-text-input-card](https://github.com/faeibson/lovelace-multiline-text-input-card) ☆`15`
1. Tuscany weather and flood alerts [shogunxam/Home-Assistant-custom-components-cfr-toscana](https://github.com/shogunxam/Home-Assistant-custom-components-cfr-toscana) ☆`7`
1. Tides for a chosen Galician port [Danieldiazi/homeassistant-meteogalicia_tides](https://github.com/Danieldiazi/homeassistant-meteogalicia_tides) ☆`4`
1. Add-on that bridges Clipsal C-Bus to MQTT [dougrathbone/cgateweb-homeassistant](https://github.com/dougrathbone/cgateweb-homeassistant) ☆`6`
1. Catalan beach water, weather, and safety [tamaygz/ha-catalunya-beaches](https://github.com/tamaygz/ha-catalunya-beaches) ☆`1`
1. Recently added Kodi shows and movies [boralyl/kodi-recently-added](https://github.com/boralyl/kodi-recently-added) ☆`13`
1. Dutch fuel prices from UnitedConsumers [metbril/home-assistant-brandstofprijzen](https://github.com/metbril/home-assistant-brandstofprijzen) ☆`10`
1. Mode eDIN+ lights, switches, and DMX [sftgunner/edinplus-integration](https://github.com/sftgunner/edinplus-integration) ☆`7`
1. Sends and learns IR on an IRTrans LAN box [schwarzenbergf/irtrans](https://github.com/schwarzenbergf/irtrans) ☆`7`
1. BLE bulbs from the Le Smart Light apps [v1ack/lelight](https://github.com/v1ack/lelight) ☆`11`
1. Telnet serial bridge for ESPHome [RoboMagus/esphome-telnet-server](https://github.com/RoboMagus/esphome-telnet-server) ☆`3`
1. Paul Novus 300 ventilation over RS-485 [BenPru/novus300_Rs485](https://github.com/BenPru/novus300_Rs485) ☆`8`



## Related

- [awesome-selfhosted](https://github.com/abordage/awesome-selfhosted) - Software you run on your own iron instead of SaaS
- [awesome-indoor-cycling](https://github.com/abordage/awesome-indoor-cycling) - Smart trainers, FTMS stacks, and virtual rides

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

- [frenck/awesome-home-assistant](https://github.com/frenck/awesome-home-assistant)
- [legovaer/best-of-hassio](https://github.com/legovaer/best-of-hassio)
- [solarkennedy/awesome-esphome-components](https://github.com/solarkennedy/awesome-esphome-components)
- [ldotlopez/awesome-homeassistant-spain](https://github.com/ldotlopez/awesome-homeassistant-spain)
- [hacf-fr/awesome-francophone-home-assistant](https://github.com/hacf-fr/awesome-francophone-home-assistant)
- [koenvervloesem/awesome-rhasspy](https://github.com/koenvervloesem/awesome-rhasspy)
- [All Contributors](https://github.com/abordage/awesome-home-assistant/graphs/contributors)

## Trademark

Awesome Home Assistant is an independent list. It is not created, endorsed, or sponsored by Home Assistant or the Open Home Foundation. "Home Assistant" and the Home Assistant logo are trademarks of the Open Home Foundation.

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
