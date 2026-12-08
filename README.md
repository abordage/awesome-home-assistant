# Awesome Home Assistant

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-home-assistant?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-835-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-home-assistant?color=blue)](https://github.com/abordage/awesome-home-assistant/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-611,394-gold)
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
  - [Frameworks](#dashboards--frameworks)
  - [Icons](#dashboards--icons)
  - [Kiosk](#dashboards--kiosk)
  - [Layout](#dashboards--layout)
  - [Lighting](#dashboards--lighting)
  - [Maps](#dashboards--maps)
  - [Media](#dashboards--media)
  - [Remotes](#dashboards--remotes)
  - [Status](#dashboards--status)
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
  - [Air Quality](#integrations--air-quality)
  - [Appliances](#integrations--appliances)
  - [Battery](#integrations--battery)
  - [Bluetooth](#integrations--bluetooth)
  - [Bridges](#integrations--bridges)
  - [Calendar](#integrations--calendar)
  - [Cameras](#integrations--cameras)
  - [Cars & EV](#integrations--cars--ev)
  - [Climate](#integrations--climate)
  - [Covers](#integrations--covers)
  - [Energy](#integrations--energy)
  - [Finance](#integrations--finance)
  - [Health](#integrations--health)
  - [Lighting](#integrations--lighting)
  - [Logging](#integrations--logging)
  - [Mail](#integrations--mail)
  - [Media](#integrations--media)
  - [Network](#integrations--network)
  - [Other](#integrations--other)
  - [Presence](#integrations--presence)
  - [Security](#integrations--security)
  - [Transport](#integrations--transport)
  - [Vacuums](#integrations--vacuums)
  - [Waste](#integrations--waste)
  - [Water](#integrations--water)
  - [Weather](#integrations--weather)
- [Tools](#tools)
- [Voice](#voice)

</details>


## Add-ons

- Repository of extra add-ons from one maintainer [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) ☆`2,671`
- The official Apps repository for Home Assistant [home-assistant/apps](https://github.com/home-assistant/apps) ☆`2,286`
- Official Zigbee2MQTT Home Assistant add-on [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) ☆`2,046`
- Community app repository, added by default [hassio-addons/repository](https://github.com/hassio-addons/repository) ☆`1,720`
- Cloudflare tunnel for remote access, no open ports [homeassistant-apps/app-cloudflared](https://github.com/homeassistant-apps/app-cloudflared) ☆`1,600`
- Browser VS Code with Home Assistant completion [hassio-addons/app-vscode](https://github.com/hassio-addons/app-vscode) ☆`698`
- Wires devices, APIs, and services in a flow editor [hassio-addons/app-node-red](https://github.com/hassio-addons/app-node-red) ☆`663`
- VPN that joins devices without opening ports [hassio-addons/app-tailscale](https://github.com/hassio-addons/app-tailscale) ☆`579`
- DNS that blocks ads and trackers on the network [hassio-addons/app-adguard-home](https://github.com/hassio-addons/app-adguard-home) ☆`566`
- SSH server and a web terminal in the frontend [hassio-addons/app-ssh](https://github.com/hassio-addons/app-ssh) ☆`553`
- Stock, shopping lists, recipes, and chores [hassio-addons/app-grocy](https://github.com/hassio-addons/app-grocy) ☆`466`
- Manages a UniFi network in the browser [hassio-addons/app-unifi](https://github.com/hassio-addons/app-unifi) ☆`394`
- Sends AirPlay audio to Chromecast speakers [hassio-addons/app-aircast](https://github.com/hassio-addons/app-aircast) ☆`412`
- Camera monitor and recorder on top of motion [hassio-addons/app-motioneye](https://github.com/hassio-addons/app-motioneye) ☆`340`
- Queries, charts, and alerts on metrics [hassio-addons/app-grafana](https://github.com/hassio-addons/app-grafana) ☆`284`
- Plays Spotify on the host, as a Connect target [hassio-addons/app-spotify-connect](https://github.com/hassio-addons/app-spotify-connect) ☆`265`
- Manages Tasmota devices and updates their firmware [hassio-addons/app-tasmoadmin](https://github.com/hassio-addons/app-tasmoadmin) ☆`262`
- Music library for local and online tracks [music-assistant/home-assistant-addon](https://github.com/music-assistant/home-assistant-addon) ☆`222`
- InfluxDB 1.x database with Chronograf and Kapacitor [hassio-addons/app-influxdb](https://github.com/hassio-addons/app-influxdb) ☆`205`
- Organizes and streams video, music, and photos [hassio-addons/app-plex](https://github.com/hassio-addons/app-plex) ☆`195`
- System monitor in the browser, with export to InfluxDB [hassio-addons/app-glances](https://github.com/hassio-addons/app-glances) ☆`193`
- GPS tracking server with no cloud [hassio-addons/app-traccar](https://github.com/hassio-addons/app-traccar) ☆`160`
- Sends AirPlay audio to Sonos and UPnP players [hassio-addons/app-airsonos](https://github.com/hassio-addons/app-airsonos) ☆`123`
- Runs CrowdSec and a firewall bouncer [crowdsecurity/home-assistant-addons](https://github.com/crowdsecurity/home-assistant-addons) ☆`100`
- Notebooks with live code, equations, and charts [hassio-addons/app-jupyterlab](https://github.com/hassio-addons/app-jupyterlab) ☆`71`
- Onion address for remote access, plus a SOCKS proxy [hassio-addons/app-tor](https://github.com/hassio-addons/app-tor) ☆`63`
- Watches who played what on a Plex server [hassio-addons/app-tautulli](https://github.com/hassio-addons/app-tautulli) ☆`46`
## AppDaemon


<a id="appdaemon--lighting"></a>
**Lighting**

- Spotify mood lights, closed to new users [NiklasReiche/ad-spotify-mood-lights-sync](https://github.com/NiklasReiche/ad-spotify-mood-lights-sync) ☆`46`

<a id="appdaemon--other"></a>
**Other**

- Runs Python automation apps and a wall dashboard [AppDaemon/appdaemon](https://github.com/AppDaemon/appdaemon) ☆`970`
- NSPanel firmware styled like a dashboard [joBr99/nspanel-lovelace-ui](https://github.com/joBr99/nspanel-lovelace-ui) ☆`998`
- Maps buttons and remotes to lights and scenes [xaviml/controllerx](https://github.com/xaviml/controllerx) ☆`372`
- Gateway from a Qolsys IQ Panel to alarm entities [xaf/qolsysgw](https://github.com/xaf/qolsysgw) ☆`223`
- Speaks the time and reminders on smart speakers [UbhiTS/ad-alexatalkingclock](https://github.com/UbhiTS/ad-alexatalkingclock) ☆`41`
## Automations


<a id="automations--blueprints"></a>
**Blueprints**

- Importable automation blueprints, maintained as a set [EPMatt/awesome-ha-blueprints](https://github.com/EPMatt/awesome-ha-blueprints) ☆`1,485`
- Window cover blueprint, with a trace analyzer [hvorragend/ha-blueprints](https://github.com/hvorragend/ha-blueprints) ☆`179`

<a id="automations--runtimes"></a>
**Runtimes**

- Python automations, with state bound to variables [custom-components/pyscript](https://github.com/custom-components/pyscript) ☆`1,202`
- Runs device actions on a schedule [nielsfaber/scheduler-component](https://github.com/nielsfaber/scheduler-component) ☆`936`
- Creates and updates entities from Node-RED [zachowj/hass-node-red](https://github.com/zachowj/hass-node-red) ☆`591`
## Clients

- Home Assistant Companion for Android [home-assistant/android](https://github.com/home-assistant/android) ☆`4,112`
- Android kiosk with voice, music, and a photo screen [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite) ☆`3,226`
- Home Assistant for Apple platforms [home-assistant/iOS](https://github.com/home-assistant/iOS) ☆`2,438`
- Touch panel kiosk for a Linux device [leukipp/touchkio](https://github.com/leukipp/touchkio) ☆`1,720`
- Controls entities from a Stream Deck and shows state [cgiesche/streamdeck-homeassistant](https://github.com/cgiesche/streamdeck-homeassistant) ☆`1,066`
- Turns an Android device into a voice-controlled display [msp1974/ViewAssist_Companion_App](https://github.com/msp1974/ViewAssist_Companion_App) ☆`556`
- Desktop widget for devices on Windows, macOS, and Linux [Robertg761/HA-Desktop-Widget](https://github.com/Robertg761/HA-Desktop-Widget) ☆`112`
## Dashboards


<a id="dashboards--calendar"></a>
**Calendar**

- Calendar card with four layouts and a visual editor [alexpfau/calendar-card-pro](https://github.com/alexpfau/calendar-card-pro) ☆`1,353`
- Calendar card with an event list and a month view [totaldebug/atomic-calendar-revive](https://github.com/totaldebug/atomic-calendar-revive) ☆`692`
- Week view of events from one or more calendars [FamousWolf/week-planner-card](https://github.com/FamousWolf/week-planner-card) ☆`529`
- Shows which trash is collected, from calendar events [idaho/hassio-trash-card](https://github.com/idaho/hassio-trash-card) ☆`391`
- Calendar card with month, week, and agenda views [superdingo101/daylight-calendar-card](https://github.com/superdingo101/daylight-calendar-card) ☆`310`

<a id="dashboards--cameras"></a>
**Cameras**

- A comprehensive camera card for Home Assistant [dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card) ☆`1,239`
- Advanced camera glance card for the AArlo integration. [twrecked/lovelace-hass-aarlo](https://github.com/twrecked/lovelace-hass-aarlo) ☆`76`

<a id="dashboards--cards"></a>
**Cards**

- Automatically populate the entities-list of cards [thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities) ☆`1,848`
- HA Lovelace card for control of scheduler entities [nielsfaber/scheduler-card](https://github.com/nielsfaber/scheduler-card) ☆`1,294`
- Energy card drawn in 2.5D [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) ☆`1,083`
- Sun Card successor: Visualize the position of the Sun [rejuvenate/lovelace-horizon-card](https://github.com/rejuvenate/lovelace-horizon-card) ☆`695`
- Swipe through Home Assistant Dashboard views on mobile. [zanna-37/hass-swipe-navigation](https://github.com/zanna-37/hass-swipe-navigation) ☆`590`
- Templatable Lovelace Configurations [iantrich/config-template-card](https://github.com/iantrich/config-template-card) ☆`576`
- Lovelace Flower Card to match the custom plant integration [Olen/lovelace-flower-card](https://github.com/Olen/lovelace-flower-card) ☆`526`
- Dynamically replace cards depending on occasion [thomasloven/lovelace-state-switch](https://github.com/thomasloven/lovelace-state-switch) ☆`480`
- A SIP client inside home assistant! [TECH7Fox/sipcore-hass-integration](https://github.com/TECH7Fox/sipcore-hass-integration) ☆`340`
- Apply restrictions to Lovelace cards [iantrich/restriction-card](https://github.com/iantrich/restriction-card) ☆`327`
- Minimalistic uptime card for Home Assistant Lovelace UI [dylandoamaral/uptime-card](https://github.com/dylandoamaral/uptime-card) ☆`342`
- Table card with flexible columns and rows [custom-cards/flex-table-card](https://github.com/custom-cards/flex-table-card) ☆`286`
- Streamline your configuration with with a card template [brunosabot/streamline-card](https://github.com/brunosabot/streamline-card) ☆`279`
- Present the data of Formula One in a pretty way [marcokreeft87/formulaone-card](https://github.com/marcokreeft87/formulaone-card) ☆`256`
- Card that shows a directional indicator on a compass [tomvanswam/compass-card](https://github.com/tomvanswam/compass-card) ☆`247`
- Honeycomb menu is a module (not a card) that can be applied [Sian-Lee-SA/honeycomb-menu](https://github.com/Sian-Lee-SA/honeycomb-menu) ☆`231`
- Improve the lovelace yaml parser for Home Assistant [thomasloven/hass-lovelace_gen](https://github.com/thomasloven/hass-lovelace_gen) ☆`242`
- Logbook card for Home Assistant UI Lovelace [royto/logbook-card](https://github.com/royto/logbook-card) ☆`231`
- Home Assistant card for controlling the Alarmo component [nielsfaber/alarmo-card](https://github.com/nielsfaber/alarmo-card) ☆`201`
- Add templates and icon_color to Home Assistant UI [Mariusthvdb/custom-ui](https://github.com/Mariusthvdb/custom-ui) ☆`166`
- Display sensor list data in a table [iantrich/list-card](https://github.com/iantrich/list-card) ☆`155`
- Minimalistic area card with sensors [junalmeida/homeassistant-minimalistic-area-card](https://github.com/junalmeida/homeassistant-minimalistic-area-card) ☆`144`
- Adds many useful extensions to, such as templating secondary [jcwillox/lovelace-canary](https://github.com/jcwillox/lovelace-canary) ☆`132`
- Live scores for tracked teams [vasqued2/ha-teamtracker-card](https://github.com/vasqued2/ha-teamtracker-card) ☆`146`
- Card showing air quality data from airvisual.com [dnguyen800/air-visual-card](https://github.com/dnguyen800/air-visual-card) ☆`111`
- Replace input_number sliders with plus and minus buttons [junkfix/numberbox-card](https://github.com/junkfix/numberbox-card) ☆`134`
- Quickly search for entities from a Lovelace card. [postlund/search-card](https://github.com/postlund/search-card) ☆`128`
- Text Divider Row [iantrich/text-divider-row](https://github.com/iantrich/text-divider-row) ☆`108`
- Shows or hides a card [PiotrMachowski/Home-Assistant-Lovelace-Local-Conditional-card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-Local-Conditional-card) ☆`126`
- Home Assistant Configuration Files Editor for Lovelace [junkfix/config-editor-card](https://github.com/junkfix/config-editor-card) ☆`102`
- Wraps any other cards and renders [swingerman/lovelace-fluid-level-background-card](https://github.com/swingerman/lovelace-fluid-level-background-card) ☆`88`
- Radial Menu Element [iantrich/radial-menu](https://github.com/iantrich/radial-menu) ☆`69`
- Send notifications directly from the dashboard [bernikr/lovelace-notify-card](https://github.com/bernikr/lovelace-notify-card) ☆`64`
- Group element for picture-elements with dynamic toggle [custom-cards/group-element](https://github.com/custom-cards/group-element) ☆`65`
- A refreshable picture card for HACS [dimagoltsman/refreshable-picture-card](https://github.com/dimagoltsman/refreshable-picture-card) ☆`42`
- Show Tracking Numbers from the Email Sensor [ljmerza/tracking-number-card](https://github.com/ljmerza/tracking-number-card) ☆`40`
- Xiaomi Smartmi Fan Lovelace card for HASS/Home Assistant. [fineemb/lovelace-fan-xiaomi](https://github.com/fineemb/lovelace-fan-xiaomi) ☆`41`
- Create cards that can be re-used, updated, and handle [daredoes/linked-lovelace-ui](https://github.com/daredoes/linked-lovelace-ui) ☆`34`
- Custom Transmission card for Home Assistant/Lovelace [amaximus/transmission-card](https://github.com/amaximus/transmission-card) ☆`42`
- Days between a date and today [a-p-z/datetime-card](https://github.com/a-p-z/datetime-card) ☆`23`
- StarLine custom card for Home Assistant [Anonym-tsk/lovelace-starline-card](https://github.com/Anonym-tsk/lovelace-starline-card) ☆`38`
- Control your browser from a card: full [mathoudebine/homeassistant-browser-control-card](https://github.com/mathoudebine/homeassistant-browser-control-card) ☆`27`
- Lovelace Departure Card for the HASL Platform [hasl-sensor/lovelace-hasl-departure-card](https://github.com/hasl-sensor/lovelace-hasl-departure-card) ☆`24`
- Companion card for the Irrigation Unlimited integration [rgc99/irrigation-unlimited-card](https://github.com/rgc99/irrigation-unlimited-card) ☆`23`
- Custom card for Budapest Public Transportation [amaximus/bkk-stop-card](https://github.com/amaximus/bkk-stop-card) ☆`17`

<a id="dashboards--charts"></a>
**Charts**

- Minimalistic graph card for Home Assistant Lovelace UI [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card) ☆`3,929`
- Highly customisable card to plot interactive graphs [dbuezas/lovelace-plotly-graph-card](https://github.com/dbuezas/lovelace-plotly-graph-card) ☆`720`
- Card to display a sankey chart. For example for power [MindFreeze/ha-sankey-chart](https://github.com/MindFreeze/ha-sankey-chart) ☆`687`
- A progress bar display for Home Assistant timers [rianadon/timer-bar-card](https://github.com/rianadon/timer-bar-card) ☆`614`
- Custom weather card with charts. [mlamberts78/weather-chart-card](https://github.com/mlamberts78/weather-chart-card) ☆`461`
- Flexible Horseshoe card. A card with a user definable [AmoebeLabs/flex-horseshoe-card](https://github.com/AmoebeLabs/flex-horseshoe-card) ☆`402`
- Modern circular gauge card for Home Assistant [selvalt7/modern-circular-gauge](https://github.com/selvalt7/modern-circular-gauge) ☆`290`
- Customizable sensor bars and gauges dashboards and Tile [cdelaet/sensor-bar-card-plus](https://github.com/cdelaet/sensor-bar-card-plus) ☆`112`
- Rain radar card using the new tiled images [Makin-Things/bom-radar-card](https://github.com/Makin-Things/bom-radar-card) ☆`122`
- Display Buienalarm and/or Buienradar data [aex351/home-assistant-neerslag-card](https://github.com/aex351/home-assistant-neerslag-card) ☆`38`

<a id="dashboards--climate"></a>
**Climate**

- Thermostat card with a round and black feel [ciotlosm/lovelace-thermostat-dark-card](https://github.com/ciotlosm/lovelace-thermostat-dark-card) ☆`748`
- Better thermostat based on better_thermostat [KartoffelToby/better-thermostat-ui-card](https://github.com/KartoffelToby/better-thermostat-ui-card) ☆`392`
- Air Purifier card for Home Assistant Lovelace UI [denysdovhan/purifier-card](https://github.com/denysdovhan/purifier-card) ☆`345`
- Minimalistic climate card [artem-sedykh/mini-climate-card](https://github.com/artem-sedykh/mini-climate-card) ☆`326`
- Minimalistic humidifier card [artem-sedykh/mini-humidifier](https://github.com/artem-sedykh/mini-humidifier) ☆`163`
- Thermostat Lovelace card [fineemb/lovelace-thermostat-card](https://github.com/fineemb/lovelace-thermostat-card) ☆`127`

<a id="dashboards--covers"></a>
**Covers**

- Cover card with homekit style vertical [konnectedvn/lovelace-vertical-slider-cover-card](https://github.com/konnectedvn/lovelace-vertical-slider-cover-card) ☆`57`
- Plug-in that provides an easy means to set 3 fixed [finity69x2/cover-position-preset-row](https://github.com/finity69x2/cover-position-preset-row) ☆`30`

<a id="dashboards--energy"></a>
**Energy**

- Power distribution card inspired by the official Energy [flixlix/power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus) ☆`1,227`
- A Lovelace Card for visualizing power distributions. [JonahKr/power-distribution-card](https://github.com/JonahKr/power-distribution-card) ☆`242`
- Use with Spain electricity hourly pricing (PVPC) [danimart1991/pvpc-hourly-pricing-card](https://github.com/danimart1991/pvpc-hourly-pricing-card) ☆`112`
- Card displays the Octopus Energy rate prices [lozzd/octopus-energy-rates-card](https://github.com/lozzd/octopus-energy-rates-card) ☆`103`
- Simple card which displays energy usage details [Sese-Schneider/ha-energy-overview-card](https://github.com/Sese-Schneider/ha-energy-overview-card) ☆`63`
- CardLinky comptatible with sensor apiEnedis [saniho/content-card-linky](https://github.com/saniho/content-card-linky) ☆`68`

<a id="dashboards--frameworks"></a>
**Frameworks**

- Build a beautiful Home Assistant dashboard easily [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) ☆`5,315`
- Bubble Card is a minimalist and customizable card collection [Clooos/Bubble-Card](https://github.com/Clooos/Bubble-Card) ☆`4,786`
- Modern, fast custom dashboard [matt8707/ha-fusion](https://github.com/matt8707/ha-fusion) ☆`3,022`
- Lovelace button-card for home assistant [custom-cards/button-card](https://github.com/custom-cards/button-card) ☆`2,544`
- UI-Lovelace-Minimalist is a "theme" for HomeAssistant [UI-Lovelace-Minimalist/UI](https://github.com/UI-Lovelace-Minimalist/UI) ☆`2,099`
- Fully auto generating UI dashboard [dwainscheeren/dwains-lovelace-dashboard](https://github.com/dwainscheeren/dwains-lovelace-dashboard) ☆`2,090`
- Control devices by mapping them onto an SVG [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) ☆`1,668`
- Minimal mobile-first dashboard [Clooos/Home-Assistant-Mobile-First](https://github.com/Clooos/Home-Assistant-Mobile-First) ☆`1,395`
- Strategy to automatically generate a dashboard [DigiLive/mushroom-strategy](https://github.com/DigiLive/mushroom-strategy) ☆`674`
- Builds dashboards from your areas [TheRealSimon42/simon42-dashboard-strategy](https://github.com/TheRealSimon42/simon42-dashboard-strategy) ☆`306`
- Dashboard edited in a graphical UI [willsanderson/Hemma](https://github.com/willsanderson/Hemma) ☆`297`

<a id="dashboards--icons"></a>
**Icons**

- Custom brand icons for Home Assistant [elax46/custom-brand-icons](https://github.com/elax46/custom-brand-icons) ☆`1,134`
- Show multiple entity states, attributes and icons in a single [marcokreeft87/room-card](https://github.com/marcokreeft87/room-card) ☆`321`
- Entity progress card [francois-le-ko4la/lovelace-entity-progress-card](https://github.com/francois-le-ko4la/lovelace-entity-progress-card) ☆`294`
- Apple SF Symbols icons ! (6000+ icons) [menahishayan/HomeAssistant-Cupertino-Icons](https://github.com/menahishayan/HomeAssistant-Cupertino-Icons) ☆`230`
- Additional icons to accompany the MDI icons [hulkhaugen/hass-bha-icons](https://github.com/hulkhaugen/hass-bha-icons) ☆`181`
- Icons for Yandex devices [iswitch/ha-yandex-icons](https://github.com/iswitch/ha-yandex-icons) ☆`80`

<a id="dashboards--kiosk"></a>
**Kiosk**

- Wall panel mode and photo screensaver for your Dashboards [j-a-n/lovelace-wallpanel](https://github.com/j-a-n/lovelace-wallpanel) ☆`896`
- Hides the Home Assistant header and/or sidebar [NemesisRE/kiosk-mode](https://github.com/NemesisRE/kiosk-mode) ☆`852`
- Voice-first kiosk for Android [knoop7/Ava-Pro](https://github.com/knoop7/Ava-Pro) ☆`617`

<a id="dashboards--layout"></a>
**Layout**

- Add CSS styles to (almost) any lovelace card [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) ☆`1,871`
- Get more control over the placement of cards. [thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card) ☆`1,266`
- Card: Group multiple cards into a single sleek card. [ofekashery/vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card) ☆`993`
- IOS-inspired clock and weather card, with animated icons [pkissling/clock-weather-card](https://github.com/pkissling/clock-weather-card) ☆`933`
- Bottom nav on phones, side nav on desktop [joseluis9595/lovelace-navbar-card](https://github.com/joseluis9595/lovelace-navbar-card) ☆`898`
- Foldable row for entities card, containing other [thomasloven/lovelace-fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row) ☆`707`
- Adds a configurable sidebar to every dashboard page [DBuit/sidebar-card](https://github.com/DBuit/sidebar-card) ☆`501`
- Sunsynk inverter power-flow card [slipx06/sunsynk-power-flow-card](https://github.com/slipx06/sunsynk-power-flow-card) ☆`410`
- Hourly weather card [decompil3d/lovelace-hourly-weather](https://github.com/decompil3d/lovelace-hourly-weather) ☆`411`
- Expander card for HomeAssistant [Alia5/lovelace-expander-card](https://github.com/Alia5/lovelace-expander-card) ☆`423`
- Per-user sidebar for dashboards [elchininet/custom-sidebar](https://github.com/elchininet/custom-sidebar) ☆`309`
- Utilizes tabs to segregate individual cards. [kinghat/tabbed-card](https://github.com/kinghat/tabbed-card) ☆`192`
- Redirects a dashboard view based on entity state [ben8p/lovelace-tab-redirect-card](https://github.com/ben8p/lovelace-tab-redirect-card) ☆`28`

<a id="dashboards--lighting"></a>
**Lighting**

- A Home Assistant card for RGB lights [bokub/rgb-light-card](https://github.com/bokub/rgb-light-card) ☆`582`
- Provides a Hue-like way to control your lights. [Gh61/lovelace-hue-like-light-card](https://github.com/Gh61/lovelace-hue-like-light-card) ☆`396`
- Additional vector icons to model Philips Hue bulbs [arallsopp/hass-hue-icons](https://github.com/arallsopp/hass-hue-icons) ☆`401`
- Control any light or switch entity [ljmerza/light-entity-card](https://github.com/ljmerza/light-entity-card) ☆`289`
- A card with a big slider for Home Assistant [nicufarmache/lovelace-big-slider-card](https://github.com/nicufarmache/lovelace-big-slider-card) ☆`104`
- Three brightness presets for dimmable lights [finity69x2/light-brightness-preset-row](https://github.com/finity69x2/light-brightness-preset-row) ☆`37`

<a id="dashboards--maps"></a>
**Maps**

- Controls map-based robot vacuums [PiotrMachowski/lovelace-xiaomi-vacuum-map-card](https://github.com/PiotrMachowski/lovelace-xiaomi-vacuum-map-card) ☆`1,965`
- 3D floor plan you draw and control [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) ☆`1,372`
- Floorplan card with a drag-and-drop editor [nicosandller/easy-floorplan](https://github.com/nicosandller/easy-floorplan) ☆`710`
- Show Zigbee2mqtt network map [azuwis/zigbee2mqtt-networkmap](https://github.com/azuwis/zigbee2mqtt-networkmap) ☆`340`
- A Map Card for Home Assistant [nathan-gs/ha-map-card](https://github.com/nathan-gs/ha-map-card) ☆`142`
- Amap map card, a remake of the official map card [fineemb/lovelace-cn-map-card](https://github.com/fineemb/lovelace-cn-map-card) ☆`52`

<a id="dashboards--media"></a>
**Media**

- Minimalistic media card for Home Assistant Lovelace UI [kalkih/mini-media-player](https://github.com/kalkih/mini-media-player) ☆`1,736`
- Completely customizable universal remote card [Nerwyn/universal-remote-card](https://github.com/Nerwyn/universal-remote-card) ☆`642`
- Home Assistant custom lovelace sonos card [punxaphil/custom-sonos-card](https://github.com/punxaphil/custom-sonos-card) ☆`334`
- Integrates plex and makes it possible to launch [JurajNyiri/PlexMeetsHomeAssistant](https://github.com/JurajNyiri/PlexMeetsHomeAssistant) ☆`153`

<a id="dashboards--remotes"></a>
**Remotes**

- Apple TV, Amazon Fire TV, Chromecast, Homatics, NVIDIA Shield [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote) ☆`1,122`
- Remote Control for LG TV WebOS [madmicio/LG-WebOS-Remote-Control](https://github.com/madmicio/LG-WebOS-Remote-Control) ☆`602`
- Generic Remote control card for HACS [dimagoltsman/generic-remote-control-card](https://github.com/dimagoltsman/generic-remote-control-card) ☆`104`

<a id="dashboards--status"></a>
**Status**

- Battery state card for Home Assistant [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) ☆`1,299`
- Show multiple entity states and attributes [benct/lovelace-multiple-entity-row](https://github.com/benct/lovelace-multiple-entity-row) ☆`960`
- Add sliders to entity cards [thomasloven/lovelace-slider-entity-row](https://github.com/thomasloven/lovelace-slider-entity-row) ☆`930`
- Custom features for tile cards and more [Nerwyn/custom-card-features](https://github.com/Nerwyn/custom-card-features) ☆`456`
- Adds highly configurable buttons that use actions [jcwillox/lovelace-paper-buttons-row](https://github.com/jcwillox/lovelace-paper-buttons-row) ☆`370`
- Lovelace custom card for tracking Vehicle status [ngocjohn/vehicle-status-card](https://github.com/ngocjohn/vehicle-status-card) ☆`314`
- Slider and button cards [AnthonMS/my-cards](https://github.com/AnthonMS/my-cards) ☆`174`
- Custom, "neumorphism" Lovelace card [Savjee/button-text-card](https://github.com/Savjee/button-text-card) ☆`131`
- Home Assistant card for collecting OpenSprinkler status [rianadon/opensprinkler-card](https://github.com/rianadon/opensprinkler-card) ☆`88`
- Frontend plugin to control fans using percent values [finity69x2/fan-percent-button-row](https://github.com/finity69x2/fan-percent-button-row) ☆`40`
- Github stats card for Home Assistant [maxwroc/github-flexi-card](https://github.com/maxwroc/github-flexi-card) ☆`33`
- Provides a customizable button row [finity69x2/binary-control-button-row](https://github.com/finity69x2/binary-control-button-row) ☆`26`
- Frontend plugin to control fans using preset modes [finity69x2/fan-mode-button-row](https://github.com/finity69x2/fan-mode-button-row) ☆`18`

<a id="dashboards--themes"></a>
**Themes**

- Themes inspired by iOS Dark and Light Mode [basnijholt/lovelace-ios-themes](https://github.com/basnijholt/lovelace-ios-themes) ☆`892`
- Neumorphic theme for Home Assistant Lovelace [qiz-li/lovelace-soft-ui](https://github.com/qiz-li/lovelace-soft-ui) ☆`892`
- LCARS theme for Home Assistant [th3jesta/ha-lcars](https://github.com/th3jesta/ha-lcars) ☆`618`
- Theme and cards in light and dark palettes [acosta290/fluvy](https://github.com/acosta290/fluvy) ☆`534`
- Soothing pastel theme for Home Assistant [catppuccin/home-assistant](https://github.com/catppuccin/home-assistant) ☆`523`
- Material Design 3 Theme for Home Assistant [Nerwyn/material-you-theme](https://github.com/Nerwyn/material-you-theme) ☆`491`
- A Calm and Clean Theme for Home Assistant [TilmanGriesel/graphite](https://github.com/TilmanGriesel/graphite) ☆`483`
- Theme inspired by visionOS for Home Assistant [Nezz/homeassistant-visionos-theme](https://github.com/Nezz/homeassistant-visionos-theme) ☆`454`
- Dark Blue Theme for Home Assistant [aFFekopp/noctis](https://github.com/aFFekopp/noctis) ☆`314`
- Additional themes for Lovelace Mushroom Cards [piitaya/lovelace-mushroom-themes](https://github.com/piitaya/lovelace-mushroom-themes) ☆`314`
- Synthwave inspired theme for Home Assistant [bbbenji/synthwave-hass](https://github.com/bbbenji/synthwave-hass) ☆`208`
- A Dark Theme for Home Assistant [seangreen2/slate_theme](https://github.com/seangreen2/slate_theme) ☆`142`
- Theme - A dark, electric blue theme that reminds the movie Your Name. [Nihvel/your_name](https://github.com/Nihvel/your_name) ☆`61`
- Cyberpunk 2077 GUI inspied Home Assistant theme [flejz/hass-cyberpunk-2077-theme](https://github.com/flejz/hass-cyberpunk-2077-theme) ☆`73`
- Midnight theme for Home Assistant [home-assistant-community-themes/midnight](https://github.com/home-assistant-community-themes/midnight) ☆`55`
- Nordic-inspired light and dark themes with blue variants. [coltondick/nordic-theme-main](https://github.com/coltondick/nordic-theme-main) ☆`45`
- Animated icons for default Home Assistant weather card [wowgamr/animated-weather-card](https://github.com/wowgamr/animated-weather-card) ☆`30`
- Transparent Blue is a sleek, modern theme featuring a transparent [JOHLC/transparentblue](https://github.com/JOHLC/transparentblue) ☆`33`
- Home Assistant theme based on Whatsapp's colors [robinwittebol/whatsapp-theme](https://github.com/robinwittebol/whatsapp-theme) ☆`18`

<a id="dashboards--vacuums"></a>
**Vacuums**

- Vacuum cleaner card for Home Assistant Lovelace UI [denysdovhan/vacuum-card](https://github.com/denysdovhan/vacuum-card) ☆`1,275`

<a id="dashboards--weather"></a>
**Weather**

- Animated weather radar: RainViewer, NOAA and DWD radar [jpettitt/weather-radar-card](https://github.com/jpettitt/weather-radar-card) ☆`480`
- Weather condition card. [r-renato/ha-card-weather-conditions](https://github.com/r-renato/ha-card-weather-conditions) ☆`300`
- Meteoalarm, Meteo-France and DWD severe weather warnings [MrBartusek/MeteoalarmCard](https://github.com/MrBartusek/MeteoalarmCard) ☆`169`
- Card for the ColorfulClouds weather [fineemb/lovelace-colorfulclouds-weather-card](https://github.com/fineemb/lovelace-colorfulclouds-weather-card) ☆`123`
- Carte dediee a l'integration Meteo-France [hacf-fr/lovelace-meteofrance-weather-card](https://github.com/hacf-fr/lovelace-meteofrance-weather-card) ☆`92`
- Lovalace Card for the AstroWeather Integration [mawinkler/astroweather-card](https://github.com/mawinkler/astroweather-card) ☆`40`
- An analog clock for Home Assistant Lovelace [tomasrudh/analogclock](https://github.com/tomasrudh/analogclock) ☆`28`
## ESPHome


<a id="esphome--appliances"></a>
**Appliances**

- Interact with Tesla vehicles over BLE using ESPHome [yoziru/esphome-tesla-ble](https://github.com/yoziru/esphome-tesla-ble) ☆`376`
- Philips 2200 and 3200 coffee machines [TillFleisch/ESPHome-Philips-Smart-Coffee](https://github.com/TillFleisch/ESPHome-Philips-Smart-Coffee) ☆`314`
- ESPHome Custom Component for the iGrill Bluetooth Thermometers [bendikwa/esphome-igrill](https://github.com/bendikwa/esphome-igrill) ☆`76`

<a id="esphome--bluetooth"></a>
**Bluetooth**

- Tested devices that proxy Bluetooth [esphome/bluetooth-proxies](https://github.com/esphome/bluetooth-proxies) ☆`373`
- Custom components for ESPHome [aronsky/esphome-components](https://github.com/aronsky/esphome-components) ☆`100`
- All of my ESPHome configuration files [barrenechea/esphome-config-files](https://github.com/barrenechea/esphome-config-files) ☆`18`

<a id="esphome--components"></a>
**Components**

- ESPHome is a system to control your ESP32, ESP8266, BK72xx, RP2040 [esphome/esphome](https://github.com/esphome/esphome) ☆`12,251`
- Drivers / components for ESPHome [slimcdk/esphome-custom-components](https://github.com/slimcdk/esphome-custom-components) ☆`76`

<a id="esphome--energy"></a>
**Energy**

- ESPHome component to monitor and control a Jikong Battery [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) ☆`1,066`
- ESPHome to add support for the Emporia Vue 2 energy monitor [emporia-vue-local/esphome](https://github.com/emporia-vue-local/esphome) ☆`824`
- Victron Mppt charger ve.direct to esphome node [KinDR007/VictronMPPT-ESPHOME](https://github.com/KinDR007/VictronMPPT-ESPHOME) ☆`419`
- Read Victron devices over Bluetooth [Fabian-Schmidt/esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble) ☆`419`
- ESPHome for reading P1 data from electricity meters. [psvanstrom/esphome-p1reader](https://github.com/psvanstrom/esphome-p1reader) ☆`348`
- ESPHome component to monitor and control a pipsolar inverter [syssi/esphome-pipsolar](https://github.com/syssi/esphome-pipsolar) ☆`162`
- ESPHome components for UPS monitoring and other hardware [bullshit/esphome-components](https://github.com/bullshit/esphome-components) ☆`109`
- Supports DLMS/Cosem IEC IEC 62056-21 Mode E (Hdlc), session [latonita/esphome-dlms-cosem](https://github.com/latonita/esphome-dlms-cosem) ☆`46`

<a id="esphome--environment"></a>
**Environment**

- Local control for Panasonic air conditioners [DomiStyle/esphome-panasonic-ac](https://github.com/DomiStyle/esphome-panasonic-ac) ☆`419`
- Esphome-econet is a package for controlling a Rheem [esphome-econet/esphome-econet](https://github.com/esphome-econet/esphome-econet) ☆`384`
- ESPHome component for AUX based air conditioners. [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component) ☆`383`
- Controls Samsung HVAC units over the bus [omerfaruk-aran/esphome_samsung_hvac_bus](https://github.com/omerfaruk-aran/esphome_samsung_hvac_bus) ☆`330`
- VoIP Stack and ESPHome: SIP audio/video calls, dashboard [n-IA-hane/esphome-intercom](https://github.com/n-IA-hane/esphome-intercom) ☆`312`
- Wired controller for LG HVAC units using ESPHome [JanM321/esphome-lg-controller](https://github.com/JanM321/esphome-lg-controller) ☆`303`
- ESPHome Ecodan heatpump [gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp) ☆`238`
- ESPHome components for MIoT devices [dhewg/esphome-miot](https://github.com/dhewg/esphome-miot) ☆`244`
- Esphome components for nibe heat pumps [elupus/esphome-nibe](https://github.com/elupus/esphome-nibe) ☆`129`
- Local control for Panasonic fresh-air units [ShadowZZP/esphome-panasonic-erv](https://github.com/ShadowZZP/esphome-panasonic-erv) ☆`21`

<a id="esphome--light"></a>
**Light**

- ESPHome integration for the Xiaomi Mijia Bedside Lamp [mmakaay/esphome-xiaomi_bslamp2](https://github.com/mmakaay/esphome-xiaomi_bslamp2) ☆`314`
- My collection of components for esphome [ssieb/esphome_components](https://github.com/ssieb/esphome_components) ☆`253`
- ESPHome custom firmware for ESP32 based Yeelight [syssi/esphome-yeelight-ceiling-light](https://github.com/syssi/esphome-yeelight-ceiling-light) ☆`243`
- ESPHOME to control DMX-512 devices via UART + RS485 module [andyboeh/esphome-dmx512](https://github.com/andyboeh/esphome-dmx512) ☆`76`

<a id="esphome--network"></a>
**Network**

- ESPHome components for wireless M-Bus meter reading [SzczepanLeon/esphome-components](https://github.com/SzczepanLeon/esphome-components) ☆`362`
- Apple HomeKit for ESPHome - Alpha WIP [rednblkx/HAP-ESPHome](https://github.com/rednblkx/HAP-ESPHome) ☆`341`
- ESPHome UART-over-TCP components and transparent UART [nebulous/esphome-uart-link](https://github.com/nebulous/esphome-uart-link) ☆`30`
- ESPHome GPS/PPS driven NTP server for home lab use [tiehfood/esphome-gps-pps-ntp-server](https://github.com/tiehfood/esphome-gps-pps-ntp-server) ☆`20`

<a id="esphome--security"></a>
**Security**

- Ratgdo for ESPHome [ratgdo/esphome-ratgdo](https://github.com/ratgdo/esphome-ratgdo) ☆`569`
- ESPHome firmware configuration and recipes [konnected-io/konnected-esphome](https://github.com/konnected-io/konnected-esphome) ☆`146`
- ESPHome lock platform for Nuki Smartlock [uriyacovy/ESPHome_nuki_lock](https://github.com/uriyacovy/ESPHome_nuki_lock) ☆`132`
- Various esphome external components for auto loading [Dilbert66/esphome-components](https://github.com/Dilbert66/esphome-components) ☆`26`

<a id="esphome--sensors"></a>
**Sensors**

- Wi-Fi motion sensing for ESP32 [francescopace/espectre](https://github.com/francescopace/espectre) ☆`9,942`
- Monitor a JBD battery system over UART or BLE [syssi/esphome-jbd-bms](https://github.com/syssi/esphome-jbd-bms) ☆`270`
## Example configurations

- Working configuration from Carlo Costanzo and the Bear [CCOSTAN/Home-AssistantConfig](https://github.com/CCOSTAN/Home-AssistantConfig) ☆`5,341`
- My configuration, a bit different that others:) [frenck/home-assistant-config](https://github.com/frenck/home-assistant-config) ☆`2,045`
- Personal configuration [arsaboo/homeassistant-config](https://github.com/arsaboo/homeassistant-config) ☆`1,965`
- Personal config with documented automations [basnijholt/home-assistant-config](https://github.com/basnijholt/home-assistant-config) ☆`1,980`
- Example Home Assistant Configs [geekofweek/homeassistant](https://github.com/geekofweek/homeassistant) ☆`1,492`
- My Home Assistant configuration files [DubhAd/Home-AssistantConfig](https://github.com/DubhAd/Home-AssistantConfig) ☆`691`
- Student Home configuration. [klaasnicolaas/Student-homeassistant-config](https://github.com/klaasnicolaas/Student-homeassistant-config) ☆`222`
- Ma configuration Home Assistant & documentation. [journaldethomas/home-assistant-config](https://github.com/journaldethomas/home-assistant-config) ☆`91`
- Ma configuration home assistant [KaoruKanon/homeassistant-config](https://github.com/KaoruKanon/homeassistant-config) ☆`69`
## Integrations


<a id="integrations--air-quality"></a>
**Air Quality**

- Adds pollen forecasts from DWD to Home Assistant. [mampfes/hacs_dwd_pollenflug](https://github.com/mampfes/hacs_dwd_pollenflug) ☆`150`
- Indoor Air Quality Sensor Component for Home Assistant [Limych/ha-iaquk](https://github.com/Limych/ha-iaquk) ☆`129`
- Integrates your (own) local Luftdaten sensor [lichtteil/local_luftdaten](https://github.com/lichtteil/local_luftdaten) ☆`56`
- Home Assistant custom component for Pollen Information in Hungary [amaximus/pollen_hu](https://github.com/amaximus/pollen_hu) ☆`18`

<a id="integrations--appliances"></a>
**Appliances**

- Control Samsung appliances on the local network [mbillow/localthings](https://github.com/mbillow/localthings) ☆`1,527`
- Detects appliance cycles from a smart plug [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) ☆`1,535`
- Haier smart home appliances [banto6/haier](https://github.com/banto6/haier) ☆`1,268`
- Alternative (and improved) Home Connect integration [ekutner/home-connect-hass](https://github.com/ekutner/home-connect-hass) ☆`1,044`
- A modern integration for Miele devices in Home Assistant [astrandb/miele](https://github.com/astrandb/miele) ☆`260`
- Xiaomi Mi Electric Rice Cooker integration for Home Assistant [syssi/xiaomi_cooker](https://github.com/syssi/xiaomi_cooker) ☆`158`
- Miele integration for Home assistant [HomeAssistant-Mods/home-assistant-miele](https://github.com/HomeAssistant-Mods/home-assistant-miele) ☆`168`
- Get the status from your Electrolux devices connected [JohNan/homeassistant-wellbeing](https://github.com/JohNan/homeassistant-wellbeing) ☆`114`
- Home assistant integration for Anycubic Printers. [adamoutler/anycubic-homeassistant](https://github.com/adamoutler/anycubic-homeassistant) ☆`18`

<a id="integrations--battery"></a>
**Battery**

- Integration to provide battery details of devices [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) ☆`1,237`
- Petlibro | Home Assistant integration [jjjonesjr33/petlibro](https://github.com/jjjonesjr33/petlibro) ☆`400`
- Integrating your Super Soco or Vmoto Soco motorcycle [drakhart/ha-vmoto-super-soco](https://github.com/drakhart/ha-vmoto-super-soco) ☆`18`
- Home Assistant Component to compute battery consumption [jugla/battery_consumption](https://github.com/jugla/battery_consumption) ☆`18`

<a id="integrations--bluetooth"></a>
**Bluetooth**

- Xiaomi devices over Wi-Fi, BLE, and Zigbee [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) ☆`6,295`
- MQTT gateway for 433MHz, IR, and BLE [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) ☆`4,137`
- Local control for Xiaomi and Aqara gateways [AlexxIT/XiaomiGateway3](https://github.com/AlexxIT/XiaomiGateway3) ☆`2,817`
- BLE monitor for passive BLE sensors [custom-components/ble_monitor](https://github.com/custom-components/ble_monitor) ☆`2,257`
- Integration that calculates body composition [dckiller51/bodymiscale](https://github.com/dckiller51/bodymiscale) ☆`354`
- Control panel for lights, locks, and alarms [gbroeckling/padspanHA](https://github.com/gbroeckling/padspanHA) ☆`310`
- Home Assistant custom integration for Tire Pressure sensors [bkbilly/tpms_ble](https://github.com/bkbilly/tpms_ble) ☆`86`
- Home assistant custom component for Yeelight bluetooth [hcoohb/hass-yeelightbt](https://github.com/hcoohb/hass-yeelightbt) ☆`54`
- Ruuvi tag BLE sensor for Home Assistant. [ruuvi-friends/ruuvi-hass.io](https://github.com/ruuvi-friends/ruuvi-hass.io) ☆`42`

<a id="integrations--bridges"></a>
**Bridges**

- Alternative firmware for ESP8266 and ESP32 based devices with easy [arendst/Tasmota](https://github.com/arendst/Tasmota) ☆`25,066`
- Zigbee to MQTT bridge, get rid of your proprietary Zigbee [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) ☆`15,901`
- Integration to manage climate systems, TVs, fans and lights [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) ☆`2,878`
- Replacement for a Milight/LimitlessLED hub hosted [sidoh/esp8266_milight_hub](https://github.com/sidoh/esp8266_milight_hub) ☆`1,051`
- Script that adds MQTT discovery support for Shellies [bieniu/ha-shellies-discovery](https://github.com/bieniu/ha-shellies-discovery) ☆`331`
- Script that adds MQTT discovery support for Shellies [bieniu/ha-shellies-discovery-gen2](https://github.com/bieniu/ha-shellies-discovery-gen2) ☆`188`
- Extension of HA mqtt_statestream integration [koying/mqtt_discoverystream_ha](https://github.com/koying/mqtt_discoverystream_ha) ☆`19`

<a id="integrations--calendar"></a>
**Calendar**

- Provides an ICS (icalendar) platform for the calendar [franc6/ics_calendar](https://github.com/franc6/ics_calendar) ☆`202`
- Shopping list integration with Grocy [Anrolosia/Shopping-List-with-Grocy](https://github.com/Anrolosia/Shopping-List-with-Grocy) ☆`63`
- Jewish Shabbat Yomtov and Holidays times and event [rt400/Jewish-Sabbaths-Holidays](https://github.com/rt400/Jewish-Sabbaths-Holidays) ☆`17`

<a id="integrations--cameras"></a>
**Cameras**

- NVR with realtime local object detection for IP cameras [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ☆`38,312`
- Low-latency camera streaming gateway [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) ☆`14,845`
- Video integration and automation platform [koush/scrypted](https://github.com/koush/scrypted) ☆`6,078`
- Real-time camera streams over WebRTC [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) ☆`2,221`
- Control for Tapo cameras as a component [JurajNyiri/HomeAssistant-Tapo-Control](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control) ☆`2,091`
- Visual intelligence for your home. [valentinfrlch/ha-llmvision](https://github.com/valentinfrlch/ha-llmvision) ☆`1,543`
- UI for facial recognition training [jakowenko/double-take](https://github.com/jakowenko/double-take) ☆`1,448`
- Integration to manage Eufy Security devices as cameras, home [fuatakgun/eufy_security](https://github.com/fuatakgun/eufy_security) ☆`1,415`
- Frigate integration for Home Assistant [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) ☆`1,325`
- Dahua Camera and Doorbell Home Assistant Integration [rroller/dahua](https://github.com/rroller/dahua) ☆`582`
- Unofficial Arlo integration. Connect cameras, doorbells, lights [twrecked/hass-aarlo](https://github.com/twrecked/hass-aarlo) ☆`488`
- Yi camera custom firmware integration [roleoroleo/yi-hack_ha_integration](https://github.com/roleoroleo/yi-hack_ha_integration) ☆`284`
- Home Assistant integration for Hikvision NVRs and IP cameras [maciej-or/hikvision_next](https://github.com/maciej-or/hikvision_next) ☆`229`
- Integration with Blue Iris Video Security Software [elad-bar/ha-blueiris](https://github.com/elad-bar/ha-blueiris) ☆`196`
- Allows to import cameras into go2rtc [felipecrs/hass-expose-camera-stream-source](https://github.com/felipecrs/hass-expose-camera-stream-source) ☆`161`
- Integration to communicate with Hikvision smart [tomasbedrich/home-assistant-hikconnect](https://github.com/tomasbedrich/home-assistant-hikconnect) ☆`78`
- Thermal Vision Sensor and Camera for Home Assistant [TheRealWaldo/thermal](https://github.com/TheRealWaldo/thermal) ☆`77`
- Camera that shows a QR code [DeerMaximum/QR-Code-Generator](https://github.com/DeerMaximum/QR-Code-Generator) ☆`62`
- Shinobi Video custom component for HA [elad-bar/ha-shinobi](https://github.com/elad-bar/ha-shinobi) ☆`54`
- Beward security Cameras and Doorbells [Limych/ha-beward](https://github.com/Limych/ha-beward) ☆`26`

<a id="integrations--cars--ev"></a>
**Cars & EV**

- HACS integration that supports Kia Connect(Uvo) [Hyundai-Kia-Connect/kia_uvo](https://github.com/Hyundai-Kia-Connect/kia_uvo) ☆`1,007`
- Tesla. This requires a refresh token be generated by third-party apps [alandtse/tesla](https://github.com/alandtse/tesla) ☆`794`
- Volkswagen Carnet Component [robinostlund/homeassistant-volkswagencarnet](https://github.com/robinostlund/homeassistant-volkswagencarnet) ☆`721`
- Ford and Lincoln vehicles, including EVs [marq24/ha-fordpass](https://github.com/marq24/ha-fordpass) ☆`701`
- Integration for electric vehicle chargers that support the Open Charge [lbbrhzn/ocpp](https://github.com/lbbrhzn/ocpp) ☆`417`
- Electric vehicle smart charging for Home Assistant. [jonasbkarlsson/ev_smart_charging](https://github.com/jonasbkarlsson/ev_smart_charging) ☆`335`
- Easee EV charger integration [nordicopen/easee_hass](https://github.com/nordicopen/easee_hass) ☆`288`
- Polestar API - Home Assistant Component [pypolestar/polestar_api](https://github.com/pypolestar/polestar_api) ☆`287`
- Go-eCharger integration using the MQTT API [syssi/homeassistant-goecharger-mqtt](https://github.com/syssi/homeassistant-goecharger-mqtt) ☆`132`
- Integration for Hypervolt EV charger [gndean/home-assistant-hypervolt-charger](https://github.com/gndean/home-assistant-hypervolt-charger) ☆`103`
- Home Assistant ChargePoint EV Charger Integration [mbillow/ha-chargepoint](https://github.com/mbillow/ha-chargepoint) ☆`89`
- Integration to receive live data sent from the LeafSpy app [jesserockz/ha-leafspy](https://github.com/jesserockz/ha-leafspy) ☆`37`
- Bouncie.com - track your car stuff [mandarons/ha-bouncie](https://github.com/mandarons/ha-bouncie) ☆`50`
- Garo wallbox - Home Assistant Component [sockless-coding/garo_wallbox](https://github.com/sockless-coding/garo_wallbox) ☆`26`

<a id="integrations--climate"></a>
**Climate**

- Local handling for Tuya devices [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) ☆`4,044`
- Auto-configure and then control your Midea M-Smart devices [wuwentao/midea_ac_lan](https://github.com/wuwentao/midea_ac_lan) ☆`1,969`
- Extra features for thermostatic radiator valves [KartoffelToby/better_thermostat](https://github.com/KartoffelToby/better_thermostat) ☆`1,609`
- Full featured Thermostat: presets, window, motion [jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat) ☆`1,323`
- Room climate control that learns the room [snazzybean/roommind](https://github.com/snazzybean/roommind) ☆`668`
- Custom Gree climate component written in Python3 [hass-gree/gree-climate](https://github.com/hass-gree/gree-climate) ☆`542`
- Smart Thermostat with PID controller for HomeAssistant [ScratMan/HASmartThermostat](https://github.com/ScratMan/HASmartThermostat) ☆`550`
- Smart areas with batteries included for Home Assistant [jseidl/magic-areas](https://github.com/jseidl/magic-areas) ☆`534`
- Xiaomi Mi Smart Fan integration for Home Assistant [syssi/xiaomi_fan](https://github.com/syssi/xiaomi_fan) ☆`510`
- Xiaomi Mi Air Purifier and Xiaomi Mi Air Humidifier [syssi/xiaomi_airpurifier](https://github.com/syssi/xiaomi_airpurifier) ☆`502`
- Adding support for controlling Midea [nbogojevic/homeassistant-midea-air-appliances-lan](https://github.com/nbogojevic/homeassistant-midea-air-appliances-lan) ☆`493`
- Wi-Fi connected Dyson devices [libdyson-wg/ha-dyson](https://github.com/libdyson-wg/ha-dyson) ☆`453`
- Xiaomi Mi and Aqara Air Conditioning Companion [syssi/xiaomi_airconditioningcompanion](https://github.com/syssi/xiaomi_airconditioningcompanion) ☆`410`
- Adds an audi connect integration to home assistant [audiconnect/audi_connect_ha](https://github.com/audiconnect/audi_connect_ha) ☆`387`
- Component for the myVAILLANT API, controls Vaillant [signalkraft/mypyllant-component](https://github.com/signalkraft/mypyllant-component) ☆`358`
- HA for Bosch thermostats [bosch-thermostat/home-assistant-bosch-custom-component](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component) ☆`330`
- Platform and related climate/sensors to support [asantaga/wiserHomeAssistantPlatform](https://github.com/asantaga/wiserHomeAssistantPlatform) ☆`336`
- Integrate Stellantis vehicles [andreadegiovine/homeassistant-stellantis-vehicles](https://github.com/andreadegiovine/homeassistant-stellantis-vehicles) ☆`314`
- Panasonic Comfort Cloud - Home Assistant Component [sockless-coding/panasonic_cc](https://github.com/sockless-coding/panasonic_cc) ☆`282`
- Smart Autotune Thermostat (SAT) works with many compatible gateways [Alexwijn/SAT](https://github.com/Alexwijn/SAT) ☆`270`
- Use with ECHONET enabled devices. [scottyphillips/echonetlite_homeassistant](https://github.com/scottyphillips/echonetlite_homeassistant) ☆`262`
- Thermostat with separate heat and cool setpoints [swingerman/ha-dual-smart-thermostat](https://github.com/swingerman/ha-dual-smart-thermostat) ☆`241`
- Integration for Winix air purifiers, dehumidifiers, and air conditioners [iprak/winix](https://github.com/iprak/winix) ☆`212`
- Panasonic Smart App integration for Home Assistant. [osk2/panasonic_smart_app](https://github.com/osk2/panasonic_smart_app) ☆`140`
- Carrier Infinity Integration for Home Assistant [dahlb/ha_carrier](https://github.com/dahlb/ha_carrier) ☆`118`
- HomeAssistant integration for Sensi thermostat [iprak/sensi](https://github.com/iprak/sensi) ☆`115`
- EVA II PRO WiFi Smart Dehumidifier [barban-dev/homeassistant-midea-dehumidifier](https://github.com/barban-dev/homeassistant-midea-dehumidifier) ☆`112`
- Integration for heatpumps handled by heishamon [kamaradclimber/heishamon-homeassistant](https://github.com/kamaradclimber/heishamon-homeassistant) ☆`106`
- Sensor of Apparent Temperature for Home Assistant. [Limych/ha-apparent-temperature](https://github.com/Limych/ha-apparent-temperature) ☆`126`
- Programmable thermostat that let you [custom-components/climate.programmable_thermostat](https://github.com/custom-components/climate.programmable_thermostat) ☆`117`
- Integrates the Kamstrup 403 heating system [golles/ha-kamstrup_403](https://github.com/golles/ha-kamstrup_403) ☆`92`
- Humidity-rise based ventilation control [Corsw/homeassistant-generic-hygrostat](https://github.com/Corsw/homeassistant-generic-hygrostat) ☆`98`
- Control Deye Dehumidifier devices [stackia/ha-deye-dehumidifier](https://github.com/stackia/ha-deye-dehumidifier) ☆`84`
- Community integration for koFEN pellet heaters [dominikamann/oekofen-pellematic-compact](https://github.com/dominikamann/oekofen-pellematic-compact) ☆`74`
- Integration for Innova 2.0 Heat Pump and AirLeaf [danielrivard/homeassistant-innova](https://github.com/danielrivard/homeassistant-innova) ☆`57`
- Plum ecoMAX boiler controller integration. [denpamusic/homeassistant-plum-ecomax](https://github.com/denpamusic/homeassistant-plum-ecomax) ☆`54`
- Provides a climate device for rooted Toon [cyberjunky/home-assistant-toon_climate](https://github.com/cyberjunky/home-assistant-toon_climate) ☆`53`
- Floureon (Broadlink based) thermostat integration [algirdasc/hass-floureon](https://github.com/algirdasc/hass-floureon) ☆`50`
- Module enabling retrieval of regional heating data [kpoppel/homeassistant-eforsyning](https://github.com/kpoppel/homeassistant-eforsyning) ☆`50`
- Climate Home Assistant component for Heatzy Pilot [cyr-ius/hass-heatzy](https://github.com/cyr-ius/hass-heatzy) ☆`48`
- Home Assistant Climate Device for controlling (not only) Samsung AC [atxbyea/samsungrac](https://github.com/atxbyea/samsungrac) ☆`69`
- Integration for Warmup heating thermostats as a HACS integration [ha-warmup/warmup](https://github.com/ha-warmup/warmup) ☆`44`
- Reads and displays sensor values [cyberjunky/home-assistant-toon_smartmeter](https://github.com/cyberjunky/home-assistant-toon_smartmeter) ☆`39`
- Control Duepi_evo based pellet stoves over wifi using ESPLink [aceindy/Duepi_EVO](https://github.com/aceindy/Duepi_EVO) ☆`40`
- Thermia Heat Pump Integration [klejejs/ha-thermia-heat-pump-integration](https://github.com/klejejs/ha-thermia-heat-pump-integration) ☆`57`
- Integration for Ebeco thermostats [joggs/home_assistant_ebeco](https://github.com/joggs/home_assistant_ebeco) ☆`37`
- Component for monitoring and administration of Wavin Sentio [djerik/wavinsentio-ha](https://github.com/djerik/wavinsentio-ha) ☆`38`
- Integration for Argoclima (Argo) climate control [nyffchanium/argoclima-integration](https://github.com/nyffchanium/argoclima-integration) ☆`32`
- Integration of ThermIQ-MQTT, providing control and logging [ThermIQ/thermiq_mqtt-ha](https://github.com/ThermIQ/thermiq_mqtt-ha) ☆`30`
- Home automation integration with Electra Smart [yonatanp/electrasmart-custom-component](https://github.com/yonatanp/electrasmart-custom-component) ☆`32`
- Mila Air Purifier (Unofficial) [sanghviharshit/ha-mila](https://github.com/sanghviharshit/ha-mila) ☆`50`
- Home Assistant Custom Component for Heliotherm Heatpumps [mbuchber/ha_heliotherm](https://github.com/mbuchber/ha_heliotherm) ☆`29`
- Allowing control of Atrea ventilation units [JurajNyiri/HomeAssistant-Atrea](https://github.com/JurajNyiri/HomeAssistant-Atrea) ☆`28`
- Use a Harmony Hub to control an IR controlled [nickneos/HA_harmony_climate_component](https://github.com/nickneos/HA_harmony_climate_component) ☆`30`
- Siku Fan Integration (Siku / Duka / Oxxify / Blauberg) [hmn/siku-integration](https://github.com/hmn/siku-integration) ☆`26`
- OJ Microline Wi-Fi thermostat [robbinjanssen/home-assistant-ojmicroline-thermostat](https://github.com/robbinjanssen/home-assistant-ojmicroline-thermostat) ☆`19`
- Home Assistant Custom Component - Generic Water Heater [dgomes/ha_generic_water_heater](https://github.com/dgomes/ha_generic_water_heater) ☆`16`
- LUNOS HRV Ventilation Fan Control for Home Assistant [rsnodgrass/hass-lunos](https://github.com/rsnodgrass/hass-lunos) ☆`31`
- Xiaomi IR Climate Component [Anonym-tsk/homeassistant-climate-xiaomi-remote](https://github.com/Anonym-tsk/homeassistant-climate-xiaomi-remote) ☆`32`

<a id="integrations--covers"></a>
**Covers**

- Leverages the Meross IoT library to integrate [albertogeniola/meross-homeassistant](https://github.com/albertogeniola/meross-homeassistant) ☆`864`

<a id="integrations--energy"></a>
**Energy**

- Calculate estimated power consumption of lights [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) ☆`1,671`
- The power of energy measurements in your house [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) ☆`1,284`
- Home Assistant integration for Anker Solix Power devices [thomluther/ha-anker-solix](https://github.com/thomluther/ha-anker-solix) ☆`1,146`
- Unofficial Octopus Energy integration [BottlecapDave/HomeAssistant-OctopusEnergy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy) ☆`1,060`
- Control Tapo devices. [petretiandrea/home-assistant-tapo-p100](https://github.com/petretiandrea/home-assistant-tapo-p100) ☆`990`
- Home Assistant integration for Huawei Solar inverters via Modbus [wlcrs/huawei_solar](https://github.com/wlcrs/huawei_solar) ☆`957`
- Integration for evcc- optimized charging of electric vehicles [marq24/ha-evcc](https://github.com/marq24/ha-evcc) ☆`941`
- Home Assistant Integration for Emporia Vue Energy Monitor [magico13/ha-emporia-vue](https://github.com/magico13/ha-emporia-vue) ☆`769`
- Solarman Stick Logger integration for Home Assistant [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman) ☆`563`
- Allows you to pull in the energy prices [custom-components/nordpool](https://github.com/custom-components/nordpool) ☆`581`
- SolaX Power Modbus custom_component [wills106/homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus) ☆`538`
- Solcast Integration for Home Assistant [BJReplay/ha-solcast-solar](https://github.com/BJReplay/ha-solcast-solar) ☆`485`
- Unofficial EcoFlow BLE Home Assistant integration [rabits/ha-ef-ble](https://github.com/rabits/ha-ef-ble) ☆`452`
- Component for reading data locally [binsentsu/home-assistant-solaredge-modbus](https://github.com/binsentsu/home-assistant-solaredge-modbus) ☆`422`
- Allows to monitor Bluetooth Low Energy (BLE) battery management [patman15/BMS_BLE-HA](https://github.com/patman15/BMS_BLE-HA) ☆`383`
- FoxESS inverter integration [nathanmarlor/foxess_modbus](https://github.com/nathanmarlor/foxess_modbus) ☆`355`
- Hoymiles inverters over Wi-Fi [suaveolent/ha-hoymiles-wifi](https://github.com/suaveolent/ha-hoymiles-wifi) ☆`364`
- Integration for spanish energy data providers [uvejota/homeassistant-edata](https://github.com/uvejota/homeassistant-edata) ☆`342`
- Complete SolarEdge Integration (Modbus/TCP) [WillCodeForCats/solaredge-modbus-multi](https://github.com/WillCodeForCats/solaredge-modbus-multi) ☆`344`
- Integration for the SolisCloud PV Monitoring portal [hultenvp/solis-sensor](https://github.com/hultenvp/solis-sensor) ☆`335`
- Integration to fetch data from the victron gx device via modbusTCP [sfstar/hass-victron](https://github.com/sfstar/hass-victron) ☆`323`
- Adds EPEX Spot data to Home Assistant. [mampfes/ha_epex_spot](https://github.com/mampfes/ha_epex_spot) ☆`326`
- Fetches spot prices from Energi Data Service [MTrab/energidataservice](https://github.com/MTrab/energidataservice) ☆`287`
- Integration to fetch day ahead energy prices from European [JaccoR/hass-entso-e](https://github.com/JaccoR/hass-entso-e) ☆`281`
- Solar Optimizer integration starts and stops [jmcollin78/solar_optimizer](https://github.com/jmcollin78/solar_optimizer) ☆`250`
- Integrate FusionSolar into your Home Assistant. [tijsverkoyen/HomeAssistant-FusionSolar](https://github.com/tijsverkoyen/HomeAssistant-FusionSolar) ☆`244`
- Experimental version of integration for Goodwe [mletenay/home-assistant-goodwe-inverter](https://github.com/mletenay/home-assistant-goodwe-inverter) ☆`247`
- & FoxESS integration. Monitor you photovoltaic installation directly [macxq/foxess-ha](https://github.com/macxq/foxess-ha) ☆`228`
- WienerNetze smart meter sensors [DarwinsBuddy/WienerNetzeSmartmeter](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter) ☆`230`
- Home battery simulator - allows you to model how much energy you [hif2k1/battery_sim](https://github.com/hif2k1/battery_sim) ☆`231`
- Uses unofficial API [PiotrMachowski/Home-Assistant-custom-components-Tauron-AMIplus](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Tauron-AMIplus) ☆`233`
- Integration to provide real-time and cumulative energy [martinarva/dynamic_energy_cost](https://github.com/martinarva/dynamic_energy_cost) ☆`209`
- Power meter integration for AMS, HAN, and P1 [toreamun/amshan-homeassistant](https://github.com/toreamun/amshan-homeassistant) ☆`179`
- A custom_component to get Enedis data consumption [saniho/apiEnedis](https://github.com/saniho/apiEnedis) ☆`175`
- Integration for monitoring GoodWe SEMS+ solar [TimSoethout/goodwe-sems-home-assistant](https://github.com/TimSoethout/goodwe-sems-home-assistant) ☆`147`
- Integrate with RCT Power inverters. [weltenwort/home-assistant-rct-power-integration](https://github.com/weltenwort/home-assistant-rct-power-integration) ☆`112`
- Home Assistant customcomponent for SunSpec modbus devices [CJNE/ha-sunspec](https://github.com/CJNE/ha-sunspec) ☆`89`
- OMIE Home Assistant Integration [luuuis/hass_omie](https://github.com/luuuis/hass_omie) ☆`82`
- Calculate Taipower [cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant](https://github.com/cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant) ☆`81`
- Read the current, daily and total Wh [robbinjanssen/home-assistant-omnik-inverter](https://github.com/robbinjanssen/home-assistant-omnik-inverter) ☆`70`
- Fuel prices at stations in France [Aohzan/hass-prixcarburant](https://github.com/Aohzan/hass-prixcarburant) ☆`57`
- Component that installs a sensor with the current [jrfernandes/ontario_energy_board](https://github.com/jrfernandes/ontario_energy_board) ☆`78`
- Home Assistant Component for Gas Stations of Spain [miguelangellv/ha-gas-station-spain](https://github.com/miguelangellv/ha-gas-station-spain) ☆`62`
- Componente para que obtiene la ultima factura y la Solar [miguelangellv/ha-octopus-spain](https://github.com/miguelangellv/ha-octopus-spain) ☆`59`
- This sensor is gathering gas usage data from PGNIG ebok page. [pawelhulek/pgnig-sensor](https://github.com/pawelhulek/pgnig-sensor) ☆`58`
- Get usage data and prices from Greenely [linsvensson/sensor.greenely](https://github.com/linsvensson/sensor.greenely) ☆`56`
- Component for reading data locally from SAJ R5 [wimb0/home-assistant-saj-r5-modbus](https://github.com/wimb0/home-assistant-saj-r5-modbus) ☆`57`
- Aids in both peak-level energy charge avoidance and spotprice-aware [elden1337/hass-peaq](https://github.com/elden1337/hass-peaq) ☆`70`
- Ferroamp MQTT sensors for EnergyHub, SSO, ESM and ESO [henricm/ha-ferroamp](https://github.com/henricm/ha-ferroamp) ☆`41`
- Score how energy is utilized based on price point [knudsvik/EnergyScore](https://github.com/knudsvik/EnergyScore) ☆`40`
- Spain electricity hourly pricing (PVPC) [azogue/ha-pvpc-custom](https://github.com/azogue/ha-pvpc-custom) ☆`36`
- HACS Integration for monitoring Norwegian grid tariff level [epaulsen/energytariff](https://github.com/epaulsen/energytariff) ☆`36`
- Home Assistant: Wibeee energy monitor custom component [luuuis/hass_wibeee](https://github.com/luuuis/hass_wibeee) ☆`32`
- Integration for EcoStruxure gateways; SmartLink, PowerTag Link [Breina/PowerTagGateway](https://github.com/Breina/PowerTagGateway) ☆`29`
- Solarfocus eco manager touch integration [LavermanJJ/home-assistant-solarfocus](https://github.com/LavermanJJ/home-assistant-solarfocus) ☆`29`
- ABB, Power-One, and FIMER SunSpec inverters [alexdelprete/ha-abb-powerone-pvi-sunspec](https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec) ☆`28`
- Actual fuel prices (super, diesel, lpg) per gasstation supported [myTselection/Carbu_com](https://github.com/myTselection/Carbu_com) ☆`40`
- SAJ eSolar Portal Sensors [djansen1987/SAJeSolar](https://github.com/djansen1987/SAJeSolar) ☆`42`
- Home Assistant integration for cloud-based Fronius Solar.web api [drc38/Fronius_solarweb](https://github.com/drc38/Fronius_solarweb) ☆`17`
- Geo Home smart meter integration for Home Assistant [mmillmor/geo_home](https://github.com/mmillmor/geo_home) ☆`34`
- Component to handle key atome (linky) -conso live feature [jugla/keyatome](https://github.com/jugla/keyatome) ☆`32`
- Reads Echelon meters via the Dabbler [jnxxx/homeassistant-dabblerdk_powermeterreader](https://github.com/jnxxx/homeassistant-dabblerdk_powermeterreader) ☆`19`
- Scraping of 5 types of fuel from 8 different fuelcompanies [J-Lindvig/Fuelprices_DK](https://github.com/J-Lindvig/Fuelprices_DK) ☆`21`
- Integration to display info about energy plan [slesinger/HomeAssistant-PREdistribuce](https://github.com/slesinger/HomeAssistant-PREdistribuce) ☆`17`

<a id="integrations--finance"></a>
**Finance**

- TooGoodToGo items stock as sensor in Home Assistant [Chouffy/home_assistant_tgtg](https://github.com/Chouffy/home_assistant_tgtg) ☆`101`
- Component which allows you to get stock updates from Yahoo finance. [iprak/yahoofinance](https://github.com/iprak/yahoofinance) ☆`123`
- Get stock data from Avanza [custom-components/sensor.avanza_stock](https://github.com/custom-components/sensor.avanza_stock) ☆`71`

<a id="integrations--health"></a>
**Health**

- Daily CPAP data from ResMed myAir [prestomation/resmed_myair_sensors](https://github.com/prestomation/resmed_myair_sensors) ☆`208`
- Sleep As Android integration for Home Assistant [IATkachenko/HA-SleepAsAndroid](https://github.com/IATkachenko/HA-SleepAsAndroid) ☆`192`
- Unofficial Home Assistant Carelink Component [yo-han/Home-Assistant-Carelink](https://github.com/yo-han/Home-Assistant-Carelink) ☆`43`

<a id="integrations--lighting"></a>
**Lighting**

- Adaptive Lighting custom component for Home Assistant [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) ☆`3,615`
- Beautiful and modern Theme [wessamlauf/homeassistant-frosted-glass-themes](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) ☆`1,086`
- Circadian Lighting [claytonjn/hass-circadian_lighting](https://github.com/claytonjn/hass-circadian_lighting) ☆`909`
- Home Assistant integration for Meross devices [krahabb/meross_lan](https://github.com/krahabb/meross_lan) ☆`783`
- A HACS repository for Govee light integration [LaggAt/hacs-govee](https://github.com/LaggAt/hacs-govee) ☆`368`
- Entity and lighting controller for managing devices [danobot/entity-controller](https://github.com/danobot/entity-controller) ☆`319`
- LED STRIP NAMED ELK-, MELK-, LEDBLE or XROCKER [dave-code-ruiz/elkbledom](https://github.com/dave-code-ruiz/elkbledom) ☆`227`
- Control the Philips Hue Play Sync devices [mvdwetering/huesyncbox](https://github.com/mvdwetering/huesyncbox) ☆`165`
- Universal Light Controller Integration for Home Assistant [monty68/uniled](https://github.com/monty68/uniled) ☆`144`
- SmartRent Locks, Thermostats, Sensors [ZacheryThomas/homeassistant-smartrent](https://github.com/ZacheryThomas/homeassistant-smartrent) ☆`133`
- AwoX mesh light integration for Home Assistant [fsaris/home-assistant-awox](https://github.com/fsaris/home-assistant-awox) ☆`94`
- Xiaomi Philips Lights integration for Home Assistant [syssi/philipslight](https://github.com/syssi/philipslight) ☆`74`
- A Jellyfish Lighting integration for Home Assistant [bdunn44/hass-jellyfish-lighting](https://github.com/bdunn44/hass-jellyfish-lighting) ☆`21`
- Integration for communication with Skydance [tomasbedrich/home-assistant-skydance](https://github.com/tomasbedrich/home-assistant-skydance) ☆`16`
- Control and monitor your Juwel [MrSleeps/Juwel-HeliaLux-Home-Assistant-Custom-Component](https://github.com/MrSleeps/Juwel-HeliaLux-Home-Assistant-Custom-Component) ☆`19`

<a id="integrations--logging"></a>
**Logging**

- Monitor Docker containers from Home Assistant [ualex73/monitor_docker](https://github.com/ualex73/monitor_docker) ☆`418`
- TrueNAS integration for Home Assistant [tomaae/homeassistant-truenas](https://github.com/tomaae/homeassistant-truenas) ☆`389`
- Monitor and control your Unraid server directly [tinkerologie/ha-unraid](https://github.com/tinkerologie/ha-unraid) ☆`264`
- Publish Home-Assistant events to Elasticsearch [legrego/homeassistant-elasticsearch](https://github.com/legrego/homeassistant-elasticsearch) ☆`163`

<a id="integrations--mail"></a>
**Mail**

- Integration providing day of package [moralmunky/Home-Assistant-Mail-And-Packages](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages) ☆`905`
- Posten integrasjon som trigger dagen nar posten [BobTheShoplifter/HomeAssistant-Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten) ☆`43`

<a id="integrations--media"></a>
**Media**

- Library manager for music and speakers [music-assistant/server](https://github.com/music-assistant/server) ☆`3,437`
- Allow control of Amazon Alexa devices [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) ☆`2,018`
- Control Yandex Station and other Alice devices [AlexxIT/YandexStation](https://github.com/AlexxIT/YandexStation) ☆`2,037`
- Integration to turn your browser into a controllable [thomasloven/hass-browser_mod](https://github.com/thomasloven/hass-browser_mod) ☆`1,863`
- Control devices through Alice or Marusia [dext0r/yandex_smart_home](https://github.com/dext0r/yandex_smart_home) ☆`1,106`
- Start Spotify playback on an idle chromecast device as well [fondberg/spotcast](https://github.com/fondberg/spotcast) ☆`814`
- SamsungTV Smart integration with SmartThings API Support. [ollo69/ha-samsungtv-smart](https://github.com/ollo69/ha-samsungtv-smart) ☆`689`
- Google Home and Nest speakers: alarms, timers and Bluetooth [leikoilja/ha-google-home](https://github.com/leikoilja/ha-google-home) ☆`581`
- Casts a dashboard to a Chromecast [b0mbays/continuously_casting_dashboards](https://github.com/b0mbays/continuously_casting_dashboards) ☆`532`
- Template media_player for Home Assistant [Sennevds/media_player.template](https://github.com/Sennevds/media_player.template) ☆`152`
- Custom media player that allows you to control [parautenbach/hass-shairport-sync](https://github.com/parautenbach/hass-shairport-sync) ☆`123`
- Support Yamaha AV receivers with the YNCA protocol [mvdwetering/yamaha_ynca](https://github.com/mvdwetering/yamaha_ynca) ☆`117`
- Sonos cloud API integration with improved TTS/alerts handling [jjlawren/sonos_cloud](https://github.com/jjlawren/sonos_cloud) ☆`142`
- Home Assistant SkyQ Media player component [RogerSelwyn/Home_Assistant_SkyQ_MediaPlayer](https://github.com/RogerSelwyn/Home_Assistant_SkyQ_MediaPlayer) ☆`112`
- Trakt integration compatible with upcoming media card [dylandoamaral/trakt-integration](https://github.com/dylandoamaral/trakt-integration) ☆`62`
- Home-assistant and api wrapper for Zidoo Media Players [wizmo2/zidoo-player](https://github.com/wizmo2/zidoo-player) ☆`44`
- Components integrates Bang & Olufsen Master Link Gateway and Beolink [giachello/mlgw](https://github.com/giachello/mlgw) ☆`35`
- Component to control BeoPlay including TVs, Speakers and others. [giachello/beoplay](https://github.com/giachello/beoplay) ☆`32`
- A Home Assistant integration for KEF speakers [N0ciple/hass-kef-connector](https://github.com/N0ciple/hass-kef-connector) ☆`31`
- Livebox TV UHD custom component for Home Assistant [AkA57/liveboxtvuhd](https://github.com/AkA57/liveboxtvuhd) ☆`44`
- Integration for Teufel smart speaker [B5r1oJ0A9G/teufel_raumfeld](https://github.com/B5r1oJ0A9G/teufel_raumfeld) ☆`43`
- Feed multiple sensors in Home Assistan and so custom cards [jtbgroup/kodi-media-sensors](https://github.com/jtbgroup/kodi-media-sensors) ☆`18`
- Control a Nuvo Grand Concerto/Essentia G multi-zone [sprocket-9/hacs-nuvo-serial](https://github.com/sprocket-9/hacs-nuvo-serial) ☆`17`
- Component for control of Virgin Media Tivo boxes [bertbert72/HomeAssistant_VirginTivo](https://github.com/bertbert72/HomeAssistant_VirginTivo) ☆`29`

<a id="integrations--network"></a>
**Network**

- Links multiple home-assistant instances [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) ☆`1,297`
- OpenID Connect authentication provider [christiaangoossens/hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth) ☆`1,199`
- Pi-hole integration with extra controls [bastgau/ha-pi-hole-v6](https://github.com/bastgau/ha-pi-hole-v6) ☆`527`
- Mikrotik router integration for Home Assistant [tomaae/homeassistant-mikrotik_router](https://github.com/tomaae/homeassistant-mikrotik_router) ☆`480`
- TP-Link and Mercusys router administration [AlexandrErohin/home-assistant-tplink-router](https://github.com/AlexandrErohin/home-assistant-tplink-router) ☆`417`
- Monitor and control your AsusWRT-powered router [Vaskivskyi/ha-asusrouter](https://github.com/Vaskivskyi/ha-asusrouter) ☆`265`
- PfSense integration with Home Assistant [travisghansen/hass-pfsense](https://github.com/travisghansen/hass-pfsense) ☆`248`
- OIDC integration for Home Assistant [cavefire/hass-openid](https://github.com/cavefire/hass-openid) ☆`219`
- Integration with EdgeOS (Ubiquiti) [elad-bar/ha-edgeos](https://github.com/elad-bar/ha-edgeos) ☆`147`
- Livebox Component for Home assistant [cyr-ius/hass-livebox-component](https://github.com/cyr-ius/hass-livebox-component) ☆`98`
- Home Assistant integration for iKuai Router [dscao/ikuai](https://github.com/dscao/ikuai) ☆`95`
- Huawei mesh router component for Home Assistant [vmakeev/huawei_mesh_router](https://github.com/vmakeev/huawei_mesh_router) ☆`82`

<a id="integrations--other"></a>
**Other**

- Xiaomi Home Integration for Home Assistant [XiaoMi/ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home) ☆`22,408`
- HACS gives you a powerful UI to handle downloads of all your custom [hacs/integration](https://github.com/hacs/integration) ☆`7,905`
- Local support for Tuya devices in Home Assistant [make-all/tuya-local](https://github.com/make-all/tuya-local) ☆`3,827`
- Control Sonoff Devices with eWeLink (original) firmware over LAN [AlexxIT/SonoffLAN](https://github.com/AlexxIT/SonoffLAN) ☆`3,366`
- A Home Assistant Integration for Bambu Lab Printers [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) ☆`2,505`
- A scary powerful toolbox for Home Assistant [frenck/spook](https://github.com/frenck/spook) ☆`2,021`
- SmartThinQ LG devices [ollo69/ha-smartthinq-sensors](https://github.com/ollo69/ha-smartthinq-sensors) ☆`1,335`
- Home Assistant Integration for Wyze devices. [SecKatie/ha-wyzeapi](https://github.com/SecKatie/ha-wyzeapi) ☆`1,019`
- Proxmox VE Custom Integration Home Assistant [dougiteixeira/proxmoxve](https://github.com/dougiteixeira/proxmoxve) ☆`1,004`
- EcoFlow Cloud Integration for Home Assistant [tolwi/hassio-ecoflow-cloud](https://github.com/tolwi/hassio-ecoflow-cloud) ☆`936`
- Thermal Comfort sensor for HA [dolezsa/thermal_comfort](https://github.com/dolezsa/thermal_comfort) ☆`941`
- Alternative Plant component of home assistant [Olen/homeassistant-plant](https://github.com/Olen/homeassistant-plant) ☆`893`
- Aqara Gateway/Hub integration for Home Assistant [niceboygithub/AqaraGateway](https://github.com/niceboygithub/AqaraGateway) ☆`651`
- Shelly smart home platform for Home Assistant [StyraHem/ShellyForHASS](https://github.com/StyraHem/ShellyForHASS) ☆`633`
- Custom component for HomeMatic(IP) that connects to OpenCCU [SukramJ/homematicip_local](https://github.com/SukramJ/homematicip_local) ☆`617`
- Garmin Connect integration allows you [cyberjunky/home-assistant-garmin_connect](https://github.com/cyberjunky/home-assistant-garmin_connect) ☆`597`
- Handles wireless switch button presses [Sian-Lee-SA/Home-Assistant-Switch-Manager](https://github.com/Sian-Lee-SA/Home-Assistant-Switch-Manager) ☆`587`
- Home Connect integration using direct communication [chris-mc1/homeconnect_local_hass](https://github.com/chris-mc1/homeconnect_local_hass) ☆`553`
- Integration to search and fetch data [Olen/home-assistant-openplantbook](https://github.com/Olen/home-assistant-openplantbook) ☆`580`
- Integration for Moonraker, Klipper [marcolivierarsenault/moonraker-home-assistant](https://github.com/marcolivierarsenault/moonraker-home-assistant) ☆`516`
- Microsoft Edge TTS for Home Assistant, no need for app_key [hasscc/hass-edge-tts](https://github.com/hasscc/hass-edge-tts) ☆`491`
- Scrape several values from one HTTP response [danieldotnl/ha-multiscrape](https://github.com/danieldotnl/ha-multiscrape) ☆`458`
- YouTube music player for homeassistant [KoljaWindeler/ytube_music_player](https://github.com/KoljaWindeler/ytube_music_player) ☆`402`
- Integration that provides real-time scores [vasqued2/ha-teamtracker](https://github.com/vasqued2/ha-teamtracker) ☆`397`
- Philips AirPurifier. Supports local CoAP protocol. [kongo09/philips-airpurifier-coap](https://github.com/kongo09/philips-airpurifier-coap) ☆`395`
- Average Sensor for Home Assistant [Limych/ha-average](https://github.com/Limych/ha-average) ☆`414`
- Fordpass integration for Home Assistant [itchannel/fordpass-ha](https://github.com/itchannel/fordpass-ha) ☆`390`
- Integrate Mercedes-Benz cars into Home-Assistant [ReneNulschDE/mbapi2020](https://github.com/ReneNulschDE/mbapi2020) ☆`366`
- Fetching lightning data from blitzortung.org [mrk-its/homeassistant-blitzortung](https://github.com/mrk-its/homeassistant-blitzortung) ☆`362`
- Home Assistant integration for PetKit devices [RobertD502/home-assistant-petkit](https://github.com/RobertD502/home-assistant-petkit) ☆`359`
- Landroid Cloud component for Home Assistant [MTrab/landroid_cloud](https://github.com/MTrab/landroid_cloud) ☆`351`
- Orbit BHyve custom component for Home Assistant [sebr/bhyve-home-assistant](https://github.com/sebr/bhyve-home-assistant) ☆`338`
- Integration for Gardena Smart System [py-smart-gardena/hass-gardena-smart-system](https://github.com/py-smart-gardena/hass-gardena-smart-system) ☆`322`
- Home Assistant TP-Link Deco Custom Component [amosyuen/ha-tplink-deco](https://github.com/amosyuen/ha-tplink-deco) ☆`311`
- Zigbee Toolkit - service for "rare" Zigbee operations using ZHA [mdeweerd/zha-toolkit](https://github.com/mdeweerd/zha-toolkit) ☆`315`
- Haier, Candy, and Hoover appliances [gvigroux/hon](https://github.com/gvigroux/hon) ☆`300`
- Custom component for declaring and setting [snarky-snark/home-assistant-variables](https://github.com/snarky-snark/home-assistant-variables) ☆`317`
- Home Assistant Raspberry Pi GPIO Integration [thecode/ha-rpi_gpio](https://github.com/thecode/ha-rpi_gpio) ☆`278`
- OpenSprinkler Integration for Home Assistant [vinteo/hass-opensprinkler](https://github.com/vinteo/hass-opensprinkler) ☆`265`
- Custom Grocy integration for Home Assistant [custom-components/grocy](https://github.com/custom-components/grocy) ☆`249`
- Home Assistant Hilo Integration via HACS [dvd-dev/hilo](https://github.com/dvd-dev/hilo) ☆`257`
- DashCast component for Home Assistant [AlexxIT/DashCast](https://github.com/AlexxIT/DashCast) ☆`280`
- Component for accessing Bosch Smart Home Controller [tschamm/boschshc-hass](https://github.com/tschamm/boschshc-hass) ☆`241`
- A Hubitat integration for Home Assistant [jason0x43/hacs-hubitat](https://github.com/jason0x43/hacs-hubitat) ☆`237`
- Virtual devices, mock hardware, and physics simulation engines [twrecked/hass-virtual](https://github.com/twrecked/hass-virtual) ☆`232`
- Home Assistant integration for MyEnergi devices [CJNE/ha-myenergi](https://github.com/CJNE/ha-myenergi) ☆`220`
- Toshiba AC integration into home-assistant.io [h4de5/home-assistant-toshiba_ac](https://github.com/h4de5/home-assistant-toshiba_ac) ☆`210`
- Home Assistant Integration for Hatch Rest Mini [dahlb/ha_hatch](https://github.com/dahlb/ha_hatch) ☆`200`
- Office 365 integration for Home Assistant [RogerSelwyn/O365-HomeAssistant](https://github.com/RogerSelwyn/O365-HomeAssistant) ☆`231`
- Showing data from eloverblik.dk [JonasPed/homeassistant-eloverblik](https://github.com/JonasPed/homeassistant-eloverblik) ☆`214`
- Unofficial Zonneplan integration [fsaris/home-assistant-zonneplan-one](https://github.com/fsaris/home-assistant-zonneplan-one) ☆`193`
- RSS Feed Integration [custom-components/feedparser](https://github.com/custom-components/feedparser) ☆`185`
- Control Dahua VTO/VTH devices from Home Assistant [myhomeiot/DahuaVTO](https://github.com/myhomeiot/DahuaVTO) ☆`211`
- Updated version of the nws_alerts [finity69x2/nws_alerts](https://github.com/finity69x2/nws_alerts) ☆`183`
- Anniversary Countdown Sensor for Home Assistant [pinkywafer/Anniversaries](https://github.com/pinkywafer/Anniversaries) ☆`196`
- Home Assistant Integration with Retry Service [amitfin/retry](https://github.com/amitfin/retry) ☆`177`
- Devices that can connect to HomeWhiz [home-assistant-HomeWhiz/home-assistant-HomeWhiz](https://github.com/home-assistant-HomeWhiz/home-assistant-HomeWhiz) ☆`166`
- Integration for Toyota Motor (North America) connected services [widewing/ha-toyota-na](https://github.com/widewing/ha-toyota-na) ☆`176`
- Access data from Web Untis [JonasJoKuJonas/homeassistant-WebUntis](https://github.com/JonasJoKuJonas/homeassistant-WebUntis) ☆`159`
- Home Automation system build in CoDeSys 3 [MichielVanwelsenaere/HomeAutomation.CoDeSys3](https://github.com/MichielVanwelsenaere/HomeAutomation.CoDeSys3) ☆`150`
- Unofficial Candy/Haier appliance integration [ofalvai/home-assistant-candy](https://github.com/ofalvai/home-assistant-candy) ☆`171`
- Toyota Connected Services integration for Home Assistant. [DurgNomis-drol/ha_toyota](https://github.com/DurgNomis-drol/ha_toyota) ☆`171`
- Home Assistant module interfacing with Mitsubishi mini-split units [dlarrick/hass-kumo](https://github.com/dlarrick/hass-kumo) ☆`144`
- Home Assistant custom component for controlling Imou devices [user2684/imou_life](https://github.com/user2684/imou_life) ☆`165`
- Zaptec charger custom component for home assistant [custom-components/zaptec](https://github.com/custom-components/zaptec) ☆`139`
- Core for Flair pucks, vents, rooms, structures [RobertD502/home-assistant-flair](https://github.com/RobertD502/home-assistant-flair) ☆`141`
- Integration for devices equipped with Gecko Alliance [gazoodle/gecko-home-assistant](https://github.com/gazoodle/gecko-home-assistant) ☆`137`
- Neviweb130 manage devices connected via a GT130 and wifi devices [claudegel/sinope-130](https://github.com/claudegel/sinope-130) ☆`134`
- Home Assistant Integration for Blueair [dahlb/ha_blueair](https://github.com/dahlb/ha_blueair) ☆`134`
- Fetches information from Aula about your children [scaarup/aula](https://github.com/scaarup/aula) ☆`127`
- Integration to track your load schedding [wernerhp/ha.integration.load_shedding](https://github.com/wernerhp/ha.integration.load_shedding) ☆`130`
- Redmond SkyKettle integration for Home Assistant [ClusterM/skykettle-ha](https://github.com/ClusterM/skykettle-ha) ☆`135`
- Home Assistant variables component [Wibias/hass-variables](https://github.com/Wibias/hass-variables) ☆`122`
- Stiebel Eltron ISG integration for Home Assistant [pail23/stiebel_eltron_isg_component](https://github.com/pail23/stiebel_eltron_isg_component) ☆`110`
- Home Assistant Custom Integration for Niko Home Control II [joleys/niko-home-control-II](https://github.com/joleys/niko-home-control-II) ☆`112`
- Breaks out specified attribute from other entities [pilotak/homeassistant-attributes](https://github.com/pilotak/homeassistant-attributes) ☆`112`
- Faciliate the reverse engeneering of Xiaomi MiIO devices [syssi/xiaomi_raw](https://github.com/syssi/xiaomi_raw) ☆`110`
- Simple yet efficient to fetch data from EVN Vietnam [trvqhuy/nestup_evn](https://github.com/trvqhuy/nestup_evn) ☆`100`
- Asterisk integration for Home Assistant [TECH7Fox/asterisk-hass-integration](https://github.com/TECH7Fox/asterisk-hass-integration) ☆`103`
- Integration for Peloton: live workout sensors [edwork/homeassistant-peloton-sensor](https://github.com/edwork/homeassistant-peloton-sensor) ☆`103`
- Remeha Home integration for Home Assistant [msvisser/remeha_home](https://github.com/msvisser/remeha_home) ☆`119`
- Ideenergy integration for home-assistant [ldotlopez/ha-ideenergy](https://github.com/ldotlopez/ha-ideenergy) ☆`102`
- Daikin Altherma custom component for home assistant [tadasdanielius/daikin_altherma](https://github.com/tadasdanielius/daikin_altherma) ☆`101`
- HP Printer Integration [elad-bar/ha-hpprinter](https://github.com/elad-bar/ha-hpprinter) ☆`115`
- An iCal Sensor for Home Assistant [tybritten/ical-sensor-homeassistant](https://github.com/tybritten/ical-sensor-homeassistant) ☆`114`
- Home Assistant integration for Google Wifi systems. [djtimca/hagooglewifi](https://github.com/djtimca/hagooglewifi) ☆`92`
- Provides sensors for Baby Buddy API endpoints. [jcgoette/baby_buddy_homeassistant](https://github.com/jcgoette/baby_buddy_homeassistant) ☆`99`
- Danfoss Ally integration for Home Assistant [MTrab/danfoss_ally](https://github.com/MTrab/danfoss_ally) ☆`85`
- Control LG Horizon settop boxes for Ziggo(NL), Magenta(AT), UPC(CH) [Sholofly/lghorizon](https://github.com/Sholofly/lghorizon) ☆`86`
- Sensor for Home Assistant that gets reset at midnight [jeroenterheerdt/HADailySensor](https://github.com/jeroenterheerdt/HADailySensor) ☆`103`
- Allows you to save current state [PiotrMachowski/Home-Assistant-custom-components-Saver](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Saver) ☆`105`
- NHL Stats API Integration Into Home Assistant [JayBlackedOut/hass-nhlapi](https://github.com/JayBlackedOut/hass-nhlapi) ☆`81`
- Monitoring and controlling Coway Airmega Purifiers [RobertD502/home-assistant-iocare](https://github.com/RobertD502/home-assistant-iocare) ☆`81`
- Long time state storage (LTSS) using Timescale DB [freol35241/ltss](https://github.com/freol35241/ltss) ☆`99`
- Rental Control system for Home Assistant [tykeal/homeassistant-rental-control](https://github.com/tykeal/homeassistant-rental-control) ☆`82`
- Update and display the status of your healthchecks.io [custom-components/healthchecksio](https://github.com/custom-components/healthchecksio) ☆`80`
- Custom_component for controlling the go-eCharger [cathiele/homeassistant-goecharger](https://github.com/cathiele/homeassistant-goecharger) ☆`99`
- Provides access to Rademacher Devices connected [peribeir/homeassistant-rademacher](https://github.com/peribeir/homeassistant-rademacher) ☆`87`
- Home Assistant custom component for openHASP [HASwitchPlate/openHASP-custom-component](https://github.com/HASwitchPlate/openHASP-custom-component) ☆`72`
- Integration for NETGEAR Meural Canvas digital art frame [GuySie/ha-meural](https://github.com/GuySie/ha-meural) ☆`72`
- Neerslag app. All-in-one package (Sensors + Card). [aex351/home-assistant-neerslag-app](https://github.com/aex351/home-assistant-neerslag-app) ☆`89`
- Nilan integration for Home Assistant [veista/nilan](https://github.com/veista/nilan) ☆`81`
- Porsche Connect custom component for Home Assistant [CJNE/ha-porscheconnect](https://github.com/CJNE/ha-porscheconnect) ☆`68`
- Component for ecowatt api exposed by french company RTE [kamaradclimber/rte-ecowatt](https://github.com/kamaradclimber/rte-ecowatt) ☆`72`
- Vaillant vSMART. [MislavMandaric/home-assistant-vaillant-vsmart](https://github.com/MislavMandaric/home-assistant-vaillant-vsmart) ☆`91`
- Retrieving sensor information from Weishaupt WEM Portal [erikkastelec/hass-WEM-Portal](https://github.com/erikkastelec/hass-WEM-Portal) ☆`69`
- Custom component for Zoom. Tracks when you are connected [raman325/ha-zoom-automation](https://github.com/raman325/ha-zoom-automation) ☆`66`
- Niu scooter integration. [marcelwestrahome/home-assistant-niu-component](https://github.com/marcelwestrahome/home-assistant-niu-component) ☆`75`
- Home Assistant Integration for Leviton LDATA and LWHEM [rwoldberg/ldata-ha](https://github.com/rwoldberg/ldata-ha) ☆`67`
- Car Wash Binary Sensor for Home Assistant [Limych/ha-car_wash](https://github.com/Limych/ha-car_wash) ☆`92`
- Integration to pull Eskom loadshedding status [swartjean/ha-eskom-loadshedding](https://github.com/swartjean/ha-eskom-loadshedding) ☆`80`
- Componente para que calcula el Balance Neto Horario para [miguelangellv/ha-balance-neto](https://github.com/miguelangellv/ha-balance-neto) ☆`67`
- Custom integration to read data from a C.M.I. [DeerMaximum/Technische-Alternative-CMI](https://github.com/DeerMaximum/Technische-Alternative-CMI) ☆`68`
- Tracks P2000 emergency events in The Netherlands. [cyberjunky/home-assistant-p2000](https://github.com/cyberjunky/home-assistant-p2000) ☆`65`
- Zwift Sensor Integration for HomeAssistant [snicker/zwift_hass](https://github.com/snicker/zwift_hass) ☆`79`
- Get online and game status of Discord users [LordBoos/discord_game](https://github.com/LordBoos/discord_game) ☆`65`
- Home Assistant Custom Component for ERSE [dgomes/ha_erse](https://github.com/dgomes/ha_erse) ☆`58`
- Allow control of HifiberryOS devices using the audiocontrol2 [willholdoway/hifiberry](https://github.com/willholdoway/hifiberry) ☆`54`
- Home Assistant integration - Spa Client [plmilord/Hass.io-custom-component-spaclient](https://github.com/plmilord/Hass.io-custom-component-spaclient) ☆`51`
- Inter RAO personal account integration [alryaz/hass-lkcomu-interrao](https://github.com/alryaz/hass-lkcomu-interrao) ☆`71`
- Home Assistant integration with Salus devices [epoplavskis/homeassistant_salus](https://github.com/epoplavskis/homeassistant_salus) ☆`72`
- A custom version of the home assistant hive component [Pyhass/Hive-Custom-Component](https://github.com/Pyhass/Hive-Custom-Component) ☆`46`
- Rollease Acmeda Automate Pulse Hub v2 integration [sillyfrog/Automate-Pulse-v2](https://github.com/sillyfrog/Automate-Pulse-v2) ☆`48`
- Virtual switches that reset after a delay [twrecked/hass-momentary](https://github.com/twrecked/hass-momentary) ☆`48`
- Integration for BenQ projectors [rrooggiieerr/homeassistant-benqprojector](https://github.com/rrooggiieerr/homeassistant-benqprojector) ☆`61`
- Reading AMS through MBus adapter [turbokongen/hass-AMS](https://github.com/turbokongen/hass-AMS) ☆`46`
- Provides sensors for all cryptocurrencies supported by CoinGecko [heyajohnny/cryptoinfo](https://github.com/heyajohnny/cryptoinfo) ☆`63`
- Upcoming satellite passes from the N2YO API [djtimca/hasatellitetracker](https://github.com/djtimca/hasatellitetracker) ☆`45`
- Retrieving sensor information from Resol KM1/KM2 [dm82m/hass-Deltasol-KM2](https://github.com/dm82m/hass-Deltasol-KM2) ☆`43`
- Home Assistant Configuration Editor Helper [junkfix/config-editor](https://github.com/junkfix/config-editor) ☆`56`
- HomeAssistant Sensor for Oilfox [chises/ha-oilfox](https://github.com/chises/ha-oilfox) ☆`44`
- Xiaomi cloud service integration [fineemb/xiaomi-cloud](https://github.com/fineemb/xiaomi-cloud) ☆`56`
- Pod Point charger status and schedule [mattrayner/pod-point-home-assistant-component](https://github.com/mattrayner/pod-point-home-assistant-component) ☆`41`
- Myjdownloader integration for home assistant [doudz/homeassistant-myjdownloader](https://github.com/doudz/homeassistant-myjdownloader) ☆`43`
- Home Assistant integration for Intex Spa [mathieu-mp/homeassistant-intex-spa](https://github.com/mathieu-mp/homeassistant-intex-spa) ☆`62`
- Ecotrend-ista Home Assistant Integration [Ludy87/ecotrend-ista](https://github.com/Ludy87/ecotrend-ista) ☆`39`
- Integration for Landerubergreifendes Hochwasser Portal [stephan192/hochwasserportal](https://github.com/stephan192/hochwasserportal) ☆`38`
- Cloud-polling component to integrate with an Evnex Charger [hardbyte/ha-evnex](https://github.com/hardbyte/ha-evnex) ☆`36`
- HACs repository that provides switches [InTheDaylight14/nginx-proxy-manager-switches](https://github.com/InTheDaylight14/nginx-proxy-manager-switches) ☆`36`
- Swedish Post Delivery integration for Home Assistant [DSorlov/swemail](https://github.com/DSorlov/swemail) ☆`51`
- Neviweb manage devices connected via GT125 [claudegel/sinope-1](https://github.com/claudegel/sinope-1) ☆`36`
- Comelit Hub/Vedo integration, you can connect [gicamm/homeassistant-comelit](https://github.com/gicamm/homeassistant-comelit) ☆`33`
- Precos dos Combustiveis Online [netsoft-ruidias/ha-custom-component-precoscombustiveis](https://github.com/netsoft-ruidias/ha-custom-component-precoscombustiveis) ☆`34`
- A custom component for Home Assistant which automates your areas. [c-st/auto_areas](https://github.com/c-st/auto_areas) ☆`33`
- (HA) sensor that returns a string based on a defined schedule [aneeshd/schedule_state](https://github.com/aneeshd/schedule_state) ☆`52`
- Integration that displays the next event of an ics link [KoljaWindeler/ics](https://github.com/KoljaWindeler/ics) ☆`55`
- VIMAR by-me integration into home-assistant.io [h4de5/home-assistant-vimar](https://github.com/h4de5/home-assistant-vimar) ☆`51`
- Home Assistant Daily Schedule Custom Component [amitfin/daily_schedule](https://github.com/amitfin/daily_schedule) ☆`32`
- Home Assistant 1-Wire via sysbus [thecode/ha-onewire-sysbus](https://github.com/thecode/ha-onewire-sysbus) ☆`30`
- Control your Chroma-enabled devices from Home Assistant [Vaskivskyi/ha-chroma](https://github.com/Vaskivskyi/ha-chroma) ☆`31`
- INGV - National Institute of Geophysics [caiosweet/Home-Assistant-custom-components-INGV](https://github.com/caiosweet/Home-Assistant-custom-components-INGV) ☆`30`
- HACS custom component for jablotron cloud integration [Pigotka/ha-cc-jablotron-cloud](https://github.com/Pigotka/ha-cc-jablotron-cloud) ☆`29`
- Homeassistant integration for weenect [eifinger/hass-weenect](https://github.com/eifinger/hass-weenect) ☆`29`
- Mjpeg Timelapse integration for Home Assistant [evilmarty/mjpeg-timelapse](https://github.com/evilmarty/mjpeg-timelapse) ☆`29`
- Home Assistant Component for Qubino Wire Pilot [piitaya/home-assistant-qubino-wire-pilot](https://github.com/piitaya/home-assistant-qubino-wire-pilot) ☆`28`
- IPX800 V4 integration for Home-Assistant [Aohzan/ipx800](https://github.com/Aohzan/ipx800) ☆`27`
- UPnP Availability sensor for Home Assistant [rytilahti/homeassistant-upnp-availability](https://github.com/rytilahti/homeassistant-upnp-availability) ☆`28`
- Home Assistant Integration for Silence Scooter [lorenzo-deluca/homeassistant-silence](https://github.com/lorenzo-deluca/homeassistant-silence) ☆`28`
- Home Assistant Component for Chargeamps [hass-chargeamps/hass-chargeamps](https://github.com/hass-chargeamps/hass-chargeamps) ☆`41`
- CEZ Distribuce - Home Assistant Sensor [zigul/HomeAssistant-CEZdistribuce](https://github.com/zigul/HomeAssistant-CEZdistribuce) ☆`45`
- Adds data from FreeAir-Connect to Home Assistant [mampfes/ha_freeair_connect](https://github.com/mampfes/ha_freeair_connect) ☆`27`
- Telenet and BASE Telemeter HACS for Belgian ISP Telenet [myTselection/telenet_telemeter](https://github.com/myTselection/telenet_telemeter) ☆`39`
- Xantech Multi-Zone Matrix Audio for Home Assistant [rsnodgrass/hass-xantech](https://github.com/rsnodgrass/hass-xantech) ☆`23`
- Home-Assistant component for Ultimaker printers [jellespijker/home-assistant-ultimaker](https://github.com/jellespijker/home-assistant-ultimaker) ☆`24`
- Home Assistant WattBox Component [eseglem/hass-wattbox](https://github.com/eseglem/hass-wattbox) ☆`22`
- Polar integration for Home Assistant [Aohzan/hass-polar](https://github.com/Aohzan/hass-polar) ☆`24`
- Service to clean up your snapshots, so you don't manually [tmonck/clean_up_snapshots](https://github.com/tmonck/clean_up_snapshots) ☆`23`
- Home Assistant Custom component to manage Selve devices [Kannix2005/homeassistant-selve](https://github.com/Kannix2005/homeassistant-selve) ☆`23`
- Homeassistant integration for FoldingAtHomeControl [eifinger/hass-foldingathomecontrol](https://github.com/eifinger/hass-foldingathomecontrol) ☆`22`
- IPX800 V5 integration for Home-Assistant [Aohzan/ipx800v5](https://github.com/Aohzan/ipx800v5) ☆`23`
- Component to integrate Narodmon cloud into Home Assistant [Limych/ha-narodmon](https://github.com/Limych/ha-narodmon) ☆`41`
- Provide monetary account balance sensors [ben8p/home-assistant-bunq-balance-sensors](https://github.com/ben8p/home-assistant-bunq-balance-sensors) ☆`21`
- Integrate PetSafe Smartfeed feeders an Scoopfree litter [dcmeglio/homeassistant-petsafe](https://github.com/dcmeglio/homeassistant-petsafe) ☆`43`
- Home Assistant custom component for GCE Eco-Devices [Aohzan/ecodevices](https://github.com/Aohzan/ecodevices) ☆`20`
- Kingspan Connect Sensor integration [masaccio/ha-kingspan-watchman-sensit](https://github.com/masaccio/ha-kingspan-watchman-sensit) ☆`21`
- Netgear Home Assistant Integration [rroller/netgear](https://github.com/rroller/netgear) ☆`20`
- Gree Extension for built in integration [mullerdavid/hass_GreeExt](https://github.com/mullerdavid/hass_GreeExt) ☆`20`
- Experimental integration supporting D-Link devices [postlund/dlink_hnap](https://github.com/postlund/dlink_hnap) ☆`44`
- Skolmat the food menu in Swedish schools and other institutions [Kaptensanders/skolmat](https://github.com/Kaptensanders/skolmat) ☆`33`
- Controlling vSmart in Vaillant+ cn app. [daxingplay/home-assistant-vaillant-plus](https://github.com/daxingplay/home-assistant-vaillant-plus) ☆`17`
- Sinope manage Sinope devices directly via the GT125 gateway [claudegel/sinope-gt125](https://github.com/claudegel/sinope-gt125) ☆`18`
- Elro Connects K1 for Home Assistant via HACS [jbouwh/ha-elro-connects](https://github.com/jbouwh/ha-elro-connects) ☆`18`
- Next five rocket launches [djtimca/harocketlaunchlive](https://github.com/djtimca/harocketlaunchlive) ☆`18`
- Tdarr Home Assistant Integration [itchannel/tdarr_ha](https://github.com/itchannel/tdarr_ha) ☆`32`
- OpenEI integration for Home Assistant [firstof9/ha-openei](https://github.com/firstof9/ha-openei) ☆`17`
- Atag One Custom components for Home-Assistant [herikw/home-assistant-custom-components](https://github.com/herikw/home-assistant-custom-components) ☆`17`
- Anniversary integration for Home Assistant [amaximus/anniversary](https://github.com/amaximus/anniversary) ☆`17`
- TapHome integration into Home Assistant. [martindybal/taphome-homeassistant](https://github.com/martindybal/taphome-homeassistant) ☆`17`
- Integration that monitors games on sale on your Steam wishlist. [boralyl/steam-wishlist](https://github.com/boralyl/steam-wishlist) ☆`37`
- Custom Home Assistant Integration for the Dobiss NXT platform [kesteraernoudt/dobiss](https://github.com/kesteraernoudt/dobiss) ☆`17`
- SureHA monitor & control your Sure Petcare devices via Home Assistant [benleb/sureha](https://github.com/benleb/sureha) ☆`37`
- Rewe Discounts Homeassistant Integration [FaserF/ha-rewe](https://github.com/FaserF/ha-rewe) ☆`16`
- Handles game events from Overwolf and broadcasts [lociii/homeassistant-overwolf-status](https://github.com/lociii/homeassistant-overwolf-status) ☆`16`
- Integration that creates a multi-zone [Petro31/ha-integration-multizone-controller](https://github.com/Petro31/ha-integration-multizone-controller) ☆`16`
- Sensor to predict if it's time to change car tires from summer [Limych/ha-snowtire](https://github.com/Limych/ha-snowtire) ☆`37`
- Play SVT Play videos and channels via home assistant [lindell/home-assistant-svt-play](https://github.com/lindell/home-assistant-svt-play) ☆`33`
- Hekr integration using python-hekr [alryaz/hass-hekr-component](https://github.com/alryaz/hass-hekr-component) ☆`36`
- Local Neptune Apex HA Integration (Aquarium Controller) [itchannel/apex-ha](https://github.com/itchannel/apex-ha) ☆`34`
- Nextbike integration for Home Assistant [syssi/nextbike](https://github.com/syssi/nextbike) ☆`26`
- Unofficial SST Cloud integration for Home Assistant [sergeylysov/sst_cloud](https://github.com/sergeylysov/sst_cloud) ☆`34`
- Google Location for HASS using the Google Geocode [gregoryduckworth/GoogleGeocode-HASS](https://github.com/gregoryduckworth/GoogleGeocode-HASS) ☆`23`
- Connect with Uhome Uponor Smatrix App [dave-code-ruiz/uhomeuponor](https://github.com/dave-code-ruiz/uhomeuponor) ☆`26`
- GeoRide integration for Home Assistant [ptimatth/GeorideHA](https://github.com/ptimatth/GeorideHA) ☆`25`
- OVH DynHost Updater Component [GuilleGF/hassio-ovh](https://github.com/GuilleGF/hassio-ovh) ☆`23`
- Enable to remote Freebox Player [Pouzor/freebox_player](https://github.com/Pouzor/freebox_player) ☆`22`
- Eaton xComfort SHC integration for Home Assistant [plamish/xcomfort](https://github.com/plamish/xcomfort) ☆`26`
- Add a Webhook service to HomeAssistant. [HCookie/Webhook-Service-home-assistant](https://github.com/HCookie/Webhook-Service-home-assistant) ☆`25`
- Custom component for Home Assistant to support Brematic devices [tefinger/hass-brematic](https://github.com/tefinger/hass-brematic) ☆`20`
- Unofficial Evonic Fire integration for Home Assistant [greghesp/ha-evonic](https://github.com/greghesp/ha-evonic) ☆`20`
- Home Assistant Sensor providing a random joke every minute. [LaggAt/ha-jokes](https://github.com/LaggAt/ha-jokes) ☆`23`
- CS:GO gamestate reporting to Home Assistant [lociii/homeassistant-csgo](https://github.com/lociii/homeassistant-csgo) ☆`22`
- Integration for minimizing heat loss through [HrGaertner/HA-vent-optimization](https://github.com/HrGaertner/HA-vent-optimization) ☆`18`
- Integration for Victor Smart-Kill WI-FI [toreamun/victorsmartkill-homeassistant](https://github.com/toreamun/victorsmartkill-homeassistant) ☆`22`
- Adds ability to switch alternative [JurajNyiri/HomeAssistant-qBitTorrentAlternativeSpeed](https://github.com/JurajNyiri/HomeAssistant-qBitTorrentAlternativeSpeed) ☆`16`
- Integration For Swatch: Color detection in images [NickM-27/swatch-hass-integration](https://github.com/NickM-27/swatch-hass-integration) ☆`16`
- Play videos from the Swedish channel 4 [lindell/home-assistant-tv4-play](https://github.com/lindell/home-assistant-tv4-play) ☆`20`
- OpenNEM Sensor for Home Assistant [bacco007/sensor.opennem](https://github.com/bacco007/sensor.opennem) ☆`19`
- Sensor that monitors a Nintendo Switch wish [custom-components/sensor.nintendo_wishlist](https://github.com/custom-components/sensor.nintendo_wishlist) ☆`19`
- Fetches loadshedding data from City of Cape Town [tinuva/ha-coct-loadshedding](https://github.com/tinuva/ha-coct-loadshedding) ☆`19`
- Uses official API to get [PiotrMachowski/Home-Assistant-custom-components-Antistorm](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Antistorm) ☆`17`

<a id="integrations--presence"></a>
**Presence**

- Bermuda Bluetooth/BLE Triangulation / Trilateration [agittins/bermuda](https://github.com/agittins/bermuda) ☆`2,195`
- ESP32 nodes for indoor positioning [ESPresense/ESPresense](https://github.com/ESPresense/ESPresense) ☆`1,554`
- Home Assistant Presence Simulation [slashback100/presence_simulation](https://github.com/slashback100/presence_simulation) ☆`1,105`
- Device tracker using Apple iCloud account & HA Mobile App data [gcobb321/icloud3](https://github.com/gcobb321/icloud3) ☆`963`
- Detect iPhones connected to local LAN, even if the phone [mudape/iphonedetect](https://github.com/mudape/iphonedetect) ☆`664`
- Flightradar24 integration [AlexandrErohin/home-assistant-flightradar24](https://github.com/AlexandrErohin/home-assistant-flightradar24) ☆`586`
- Component to integrate with OpenStreetMap Reverse Geocode [custom-components/places](https://github.com/custom-components/places) ☆`223`
- Home Assistant integration for TryFi Dog Collar GPS monitoring. [sbabcock23/hass-tryfi](https://github.com/sbabcock23/hass-tryfi) ☆`83`
- Device tracker for ZTE Routers in Home Assistant [juacas/zte_tracker](https://github.com/juacas/zte_tracker) ☆`44`
- Tracks devices using the arp-scan liinux [cyberjunky/home-assistant-arpscan_tracker](https://github.com/cyberjunky/home-assistant-arpscan_tracker) ☆`41`
- Microsoft Graph API Presence Integration [geoffreylagaisse/Hass-Microsoft-Graph](https://github.com/geoffreylagaisse/Hass-Microsoft-Graph) ☆`34`

<a id="integrations--security"></a>
**Security**

- Easy to use alarm system integration for Home Assistant [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo) ☆`2,392`
- Nest Protect integration. This will allow you to integrate [iMicknl/ha-nest-protect](https://github.com/iMicknl/ha-nest-protect) ☆`503`
- Home Assistant integration for managing Z-Wave enabled locks [FutureTense/keymaster](https://github.com/FutureTense/keymaster) ☆`354`
- Israeli Oref Alerts [amitfin/oref_alert](https://github.com/amitfin/oref_alert) ☆`214`
- Allow to interface with Alarm.com [pyalarmdotcom/alarmdotcom](https://github.com/pyalarmdotcom/alarmdotcom) ☆`169`
- Contains the new securitas direct API that can [guerrerotook/securitas-direct-new-api](https://github.com/guerrerotook/securitas-direct-new-api) ☆`140`
- Visonic Custom Component for integration with Home Assistant [davesmeghead/visonic](https://github.com/davesmeghead/visonic) ☆`112`
- JABLOTRON 100+ alarm system [kukulich/home-assistant-jablotron100](https://github.com/kukulich/home-assistant-jablotron100) ☆`105`
- Integration to Sector Alarm for Home Assistant [gjohansson-ST/sector](https://github.com/gjohansson-ST/sector) ☆`63`
- HomeAssistant integration for Noonlight [konnected-io/noonlight-hass](https://github.com/konnected-io/noonlight-hass) ☆`78`
- Integration (installable through HACS) for Interlogix ZeroWire [caronc/ha-ultrasync](https://github.com/caronc/ha-ultrasync) ☆`40`
- Israeli Red Alert Service for Home Assistant [idodov/RedAlert](https://github.com/idodov/RedAlert) ☆`62`
- PIK intercom [alryaz/hass-pik-intercom](https://github.com/alryaz/hass-pik-intercom) ☆`63`
- Pandora car alarm and telemetry [alryaz/hass-pandora-cas](https://github.com/alryaz/hass-pandora-cas) ☆`61`
- Home Assistant custom component for Eldes Alarm system [augustas2/eldes](https://github.com/augustas2/eldes) ☆`23`
- Home Assistant custom component for Pandora Car Alarm System [turbulator/pandora-cas](https://github.com/turbulator/pandora-cas) ☆`49`

<a id="integrations--transport"></a>
**Transport**

- Swedish Public Transport Sensor (HASL) [hasl-sensor/integration](https://github.com/hasl-sensor/integration) ☆`52`
- Retrieving departure times for Public Transport [bremor/public_transport_victoria](https://github.com/bremor/public_transport_victoria) ☆`50`
- Simple sensor to retrieve departures from Transport [morosanmihail/HA-LondonTfL](https://github.com/morosanmihail/HA-LondonTfL) ☆`43`
- HomeAssistant custom component for Budapest public transportation [amaximus/bkk_stop](https://github.com/amaximus/bkk_stop) ☆`43`
- Metlink Wellington Public Transport integration for Home Assistant [make-all/metlink-nz](https://github.com/make-all/metlink-nz) ☆`18`
- Ile-de-France transit [droso-hass/idfm](https://github.com/droso-hass/idfm) ☆`32`
- Custom sensor to have the arrival time of the EMT Madrid buses [fermartv/emt_madrid](https://github.com/fermartv/emt_madrid) ☆`25`
- Get departure times for swedish public [TekniskSupport/home-assistant-resrobot](https://github.com/TekniskSupport/home-assistant-resrobot) ☆`18`

<a id="integrations--vacuums"></a>
**Vacuums**

- Cloud replacement for vacuum robots enabling local-only operation [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) ☆`10,113`
- Integration for Dreame robot vacuums with map support [Tasshack/dreame-vacuum](https://github.com/Tasshack/dreame-vacuum) ☆`2,343`
- Cloud map [PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) ☆`1,439`
- Home Assistant integration for Mammotion lawn mowers [mikey0000/Mammotion-HA](https://github.com/mikey0000/Mammotion-HA) ☆`566`
- Home Assistant Custom Component for Bosch Indego Lawn Mower [sander1988/Indego](https://github.com/sander1988/Indego) ☆`105`
- Control vacuum using Weback app [Jezza34000/homeassistant_weback_component](https://github.com/Jezza34000/homeassistant_weback_component) ☆`39`
- Hacky support for Viomi SE (V-RVCLM21A) [marotoweb/home-assistant-vacuum-viomise](https://github.com/marotoweb/home-assistant-vacuum-viomise) ☆`24`
- A Home Assistant integration to turn your vacuum into an audio player. [definitio/ha-sox](https://github.com/definitio/ha-sox) ☆`26`

<a id="integrations--waste"></a>
**Waste**

- Garbage collection schedule framework [mampfes/hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) ☆`2,350`
- UK Council Bin Collection Data Parser Outputting Bin Data [robbrad/UKBinCollectionData](https://github.com/robbrad/UKBinCollectionData) ☆`374`
- Dutch and Belgian waste collection sensors [pippyn/Home-Assistant-Sensor-Afvalbeheer](https://github.com/pippyn/Home-Assistant-Sensor-Afvalbeheer) ☆`386`
- Provides sensors for some Dutch waste collectors [xirixiz/homeassistant-afvalwijzer](https://github.com/xirixiz/homeassistant-afvalwijzer) ☆`256`
- Provides sensors for multiple Dutch waste collectors. [heyajohnny/afvalinfo](https://github.com/heyajohnny/afvalinfo) ☆`119`
- Waste collection & recycling park schedules for Belgium [olibos/HomeAssistant-RecycleApp](https://github.com/olibos/HomeAssistant-RecycleApp) ☆`62`
- FKF Budapest Garbage Collection [amaximus/fkf-garbage-collection](https://github.com/amaximus/fkf-garbage-collection) ☆`27`
- Fetches garbage pickup dates for parts [cyberjunky/home-assistant-hvcgroep](https://github.com/cyberjunky/home-assistant-hvcgroep) ☆`23`
- Stadtreinigung Hamburg - get garbage [custom-components/sensor.stadtreinigung_hamburg](https://github.com/custom-components/sensor.stadtreinigung_hamburg) ☆`31`

<a id="integrations--water"></a>
**Water**

- Smart Irrigation custom component for Home Assistant [altmenorg/HAsmartirrigation](https://github.com/altmenorg/HAsmartirrigation) ☆`575`
- Irrigation controller for Home Assistant [rgc99/irrigation_unlimited](https://github.com/rgc99/irrigation_unlimited) ☆`472`
- Irrigation custom component for Home Assistant [petergridge/Irrigation-V5](https://github.com/petergridge/Irrigation-V5) ☆`117`
- Maytronics Dolphin pool cleaner [sh00t2kill/dolphin-robot](https://github.com/sh00t2kill/dolphin-robot) ☆`83`
- Add support for Mixergy's smart water tank [tomasmcguinness/homeassistant-mixergy](https://github.com/tomasmcguinness/homeassistant-mixergy) ☆`42`
- Pool Math for Home Assistant [rsnodgrass/hass-poolmath](https://github.com/rsnodgrass/hass-poolmath) ☆`45`

<a id="integrations--weather"></a>
**Weather**

- Replacement for the default Dark Sky integration [Pirate-Weather/pirate-weather-ha](https://github.com/Pirate-Weather/pirate-weather-ha) ☆`580`
- Personal weather station data [cytech/Home-Assistant-wundergroundpws](https://github.com/cytech/Home-Assistant-wundergroundpws) ☆`371`
- Deutscher Wetterdienst integration for Home-Assistant [FL550/dwd_weather](https://github.com/FL550/dwd_weather) ☆`381`
- Retrieving weather information from the Bureau [bremor/bureau_of_meteorology](https://github.com/bremor/bureau_of_meteorology) ☆`299`
- Yandex weather intergration for Home Assistant [IATkachenko/HA-YandexWeather](https://github.com/IATkachenko/HA-YandexWeather) ☆`224`
- Integrates KNMI weather service (via Weerlive.nl) [golles/ha-knmi](https://github.com/golles/ha-knmi) ☆`168`
- Integration that gives you a sensor with weather [custom-components/weatheralerts](https://github.com/custom-components/weatheralerts) ☆`161`
- Asynchronous Astro Weather Forecast for Home Assistant [mawinkler/astroweather](https://github.com/mawinkler/astroweather) ☆`162`
- ColorfulClouds weather integration [fineemb/Colorfulclouds-weather](https://github.com/fineemb/Colorfulclouds-weather) ☆`157`
- Gismeteo Weather Provider for Home Assistant [Limych/ha-gismeteo](https://github.com/Limych/ha-gismeteo) ☆`164`
- Integrates weather data (measurements and forecasts) [hg1337/homeassistant-dwd](https://github.com/hg1337/homeassistant-dwd) ☆`137`
- Sensor that uses the OpenWeatherMap API to get [petergridge/openweathermaphistory](https://github.com/petergridge/openweathermaphistory) ☆`78`
- Italian Civil Protection weather [caiosweet/Home-Assistant-custom-components-DPC-Alert](https://github.com/caiosweet/Home-Assistant-custom-components-DPC-Alert) ☆`64`
- Israel Meteorological Service (IMS) integration component [GuyKh/ims-custom-component](https://github.com/GuyKh/ims-custom-component) ☆`61`
- Enables local support for Ambient Weather personal weather [tlskinneriv/awnet_local](https://github.com/tlskinneriv/awnet_local) ☆`42`
- Integration that gives you weather info [Danieldiazi/homeassistant-meteogalicia](https://github.com/Danieldiazi/homeassistant-meteogalicia) ☆`22`
- Clientraw weather parser (clientraw.txt) [pilotak/homeassistant-clientraw](https://github.com/pilotak/homeassistant-clientraw) ☆`19`
- Uses official API to get [PiotrMachowski/Home-Assistant-custom-components-Burze.dzis.net](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Burze.dzis.net) ☆`42`
## Tools

- Open source home automation that puts local control and privacy [home-assistant/core](https://github.com/home-assistant/core) ☆`92,781`
- Control the system from AI assistants [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ☆`8,347`
- Visual editor for ESPHome displays [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) ☆`1,171`
- Flash ESP devices in the browser [esphome/esp-web-tools](https://github.com/esphome/esp-web-tools) ☆`709`
- Keep track of missing entities and actions in your config files [dummylabs/thewatchman](https://github.com/dummylabs/thewatchman) ☆`707`
- Improved Backup Service that can Automatically Remove [jcwillox/hass-auto-backup](https://github.com/jcwillox/hass-auto-backup) ☆`468`
- Configuration UI for Home Assistant [danielperna84/hass-configurator](https://github.com/danielperna84/hass-configurator) ☆`338`
- NodeJS RESTful API which can be used to report the state [philhawthorne/ha-dockermon](https://github.com/philhawthorne/ha-dockermon) ☆`287`
- Explore and analyse your Home Assistant data [robmarkcole/HASS-data-detective](https://github.com/robmarkcole/HASS-data-detective) ☆`208`
## Voice

- Local voice satellite on an Echo Dot [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) ☆`1,784`
- Local voice assistant for old Echo devices [wilbowes/EchoMuse](https://github.com/wilbowes/EchoMuse) ☆`1,648`
- Conversation agent that controls devices [jekalmin/extended_openai_conversation](https://github.com/jekalmin/extended_openai_conversation) ☆`1,465`
- Local voice firmware for the Echo Show 5 [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) ☆`1,009`
- Home Assistant Voice PE [esphome/home-assistant-voice-pe](https://github.com/esphome/home-assistant-voice-pe) ☆`792`
- Suggests automations for new devices with AI [ITSpecialist111/ai_automation_suggester](https://github.com/ITSpecialist111/ai_automation_suggester) ☆`815`
- Wyoming server for speech to text [OHF-Voice/wyoming-faster-whisper](https://github.com/OHF-Voice/wyoming-faster-whisper) ☆`422`
- Wyoming protocol server for Piper text to speech system [OHF-Voice/wyoming-piper](https://github.com/OHF-Voice/wyoming-piper) ☆`231`
- Control devices from Tmall Genie, Xiaoai, and Xiaodu speakers [Blear/HassLife](https://github.com/Blear/HassLife) ☆`221`
- Wyoming server for wake word detection [rhasspy/wyoming-openwakeword](https://github.com/rhasspy/wyoming-openwakeword) ☆`210`
- Integration for RHVoice - a local text-to-speech engine. [definitio/ha-rhvoice](https://github.com/definitio/ha-rhvoice) ☆`54`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Open source home automation that puts local control and privacy [home-assistant/core](https://github.com/home-assistant/core) ☆`92,781`
1. NVR with realtime local object detection for IP cameras [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ☆`38,312`
1. Alternative firmware for ESP8266 and ESP32 based devices with easy [arendst/Tasmota](https://github.com/arendst/Tasmota) ☆`25,066`
1. Xiaomi Home Integration for Home Assistant [XiaoMi/ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home) ☆`22,408`
1. Zigbee to MQTT bridge, get rid of your proprietary Zigbee [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) ☆`15,901`
1. Low-latency camera streaming gateway [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) ☆`14,845`
1. ESPHome is a system to control your ESP32, ESP8266, BK72xx, RP2040 [esphome/esphome](https://github.com/esphome/esphome) ☆`12,251`
1. Cloud replacement for vacuum robots enabling local-only operation [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) ☆`10,113`
1. Wi-Fi motion sensing for ESP32 [francescopace/espectre](https://github.com/francescopace/espectre) ☆`9,942`
1. Control the system from AI assistants [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ☆`8,347`
1. HACS gives you a powerful UI to handle downloads of all your custom [hacs/integration](https://github.com/hacs/integration) ☆`7,905`
1. Xiaomi devices over Wi-Fi, BLE, and Zigbee [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) ☆`6,295`
1. Video integration and automation platform [koush/scrypted](https://github.com/koush/scrypted) ☆`6,078`
1. Working configuration from Carlo Costanzo and the Bear [CCOSTAN/Home-AssistantConfig](https://github.com/CCOSTAN/Home-AssistantConfig) ☆`5,341`
1. Build a beautiful Home Assistant dashboard easily [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) ☆`5,315`
1. Bubble Card is a minimalist and customizable card collection [Clooos/Bubble-Card](https://github.com/Clooos/Bubble-Card) ☆`4,786`
1. MQTT gateway for 433MHz, IR, and BLE [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) ☆`4,137`
1. Home Assistant Companion for Android [home-assistant/android](https://github.com/home-assistant/android) ☆`4,112`
1. Local handling for Tuya devices [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) ☆`4,044`
1. Minimalistic graph card for Home Assistant Lovelace UI [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card) ☆`3,929`
1. Local support for Tuya devices in Home Assistant [make-all/tuya-local](https://github.com/make-all/tuya-local) ☆`3,827`
1. Adaptive Lighting custom component for Home Assistant [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) ☆`3,615`
1. Library manager for music and speakers [music-assistant/server](https://github.com/music-assistant/server) ☆`3,437`
1. Control Sonoff Devices with eWeLink (original) firmware over LAN [AlexxIT/SonoffLAN](https://github.com/AlexxIT/SonoffLAN) ☆`3,366`
1. Android kiosk with voice, music, and a photo screen [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite) ☆`3,226`
1. Modern, fast custom dashboard [matt8707/ha-fusion](https://github.com/matt8707/ha-fusion) ☆`3,022`
1. Integration to manage climate systems, TVs, fans and lights [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) ☆`2,878`
1. Local control for Xiaomi and Aqara gateways [AlexxIT/XiaomiGateway3](https://github.com/AlexxIT/XiaomiGateway3) ☆`2,817`
1. Repository of extra add-ons from one maintainer [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) ☆`2,671`
1. Lovelace button-card for home assistant [custom-cards/button-card](https://github.com/custom-cards/button-card) ☆`2,544`
1. A Home Assistant Integration for Bambu Lab Printers [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) ☆`2,505`
1. Home Assistant for Apple platforms [home-assistant/iOS](https://github.com/home-assistant/iOS) ☆`2,438`
1. Easy to use alarm system integration for Home Assistant [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo) ☆`2,392`
1. Garbage collection schedule framework [mampfes/hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) ☆`2,350`
1. Integration for Dreame robot vacuums with map support [Tasshack/dreame-vacuum](https://github.com/Tasshack/dreame-vacuum) ☆`2,343`
1. The official Apps repository for Home Assistant [home-assistant/apps](https://github.com/home-assistant/apps) ☆`2,286`
1. BLE monitor for passive BLE sensors [custom-components/ble_monitor](https://github.com/custom-components/ble_monitor) ☆`2,257`
1. Real-time camera streams over WebRTC [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) ☆`2,221`
1. Bermuda Bluetooth/BLE Triangulation / Trilateration [agittins/bermuda](https://github.com/agittins/bermuda) ☆`2,195`
1. UI-Lovelace-Minimalist is a "theme" for HomeAssistant [UI-Lovelace-Minimalist/UI](https://github.com/UI-Lovelace-Minimalist/UI) ☆`2,099`
1. Control for Tapo cameras as a component [JurajNyiri/HomeAssistant-Tapo-Control](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control) ☆`2,091`
1. Fully auto generating UI dashboard [dwainscheeren/dwains-lovelace-dashboard](https://github.com/dwainscheeren/dwains-lovelace-dashboard) ☆`2,090`
1. Official Zigbee2MQTT Home Assistant add-on [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) ☆`2,046`
1. My configuration, a bit different that others:) [frenck/home-assistant-config](https://github.com/frenck/home-assistant-config) ☆`2,045`
1. Control Yandex Station and other Alice devices [AlexxIT/YandexStation](https://github.com/AlexxIT/YandexStation) ☆`2,037`
1. A scary powerful toolbox for Home Assistant [frenck/spook](https://github.com/frenck/spook) ☆`2,021`
1. Allow control of Amazon Alexa devices [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) ☆`2,018`
1. Personal config with documented automations [basnijholt/home-assistant-config](https://github.com/basnijholt/home-assistant-config) ☆`1,980`
1. Auto-configure and then control your Midea M-Smart devices [wuwentao/midea_ac_lan](https://github.com/wuwentao/midea_ac_lan) ☆`1,969`
1. Controls map-based robot vacuums [PiotrMachowski/lovelace-xiaomi-vacuum-map-card](https://github.com/PiotrMachowski/lovelace-xiaomi-vacuum-map-card) ☆`1,965`
1. Personal configuration [arsaboo/homeassistant-config](https://github.com/arsaboo/homeassistant-config) ☆`1,965`
1. Add CSS styles to (almost) any lovelace card [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) ☆`1,871`
1. Integration to turn your browser into a controllable [thomasloven/hass-browser_mod](https://github.com/thomasloven/hass-browser_mod) ☆`1,863`
1. Automatically populate the entities-list of cards [thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities) ☆`1,848`
1. Local voice satellite on an Echo Dot [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) ☆`1,784`
1. Minimalistic media card for Home Assistant Lovelace UI [kalkih/mini-media-player](https://github.com/kalkih/mini-media-player) ☆`1,736`
1. Community app repository, added by default [hassio-addons/repository](https://github.com/hassio-addons/repository) ☆`1,720`
1. Touch panel kiosk for a Linux device [leukipp/touchkio](https://github.com/leukipp/touchkio) ☆`1,720`
1. Calculate estimated power consumption of lights [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) ☆`1,671`
1. Control devices by mapping them onto an SVG [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) ☆`1,668`
1. Local voice assistant for old Echo devices [wilbowes/EchoMuse](https://github.com/wilbowes/EchoMuse) ☆`1,648`
1. Extra features for thermostatic radiator valves [KartoffelToby/better_thermostat](https://github.com/KartoffelToby/better_thermostat) ☆`1,609`
1. Cloudflare tunnel for remote access, no open ports [homeassistant-apps/app-cloudflared](https://github.com/homeassistant-apps/app-cloudflared) ☆`1,600`
1. ESP32 nodes for indoor positioning [ESPresense/ESPresense](https://github.com/ESPresense/ESPresense) ☆`1,554`
1. Visual intelligence for your home. [valentinfrlch/ha-llmvision](https://github.com/valentinfrlch/ha-llmvision) ☆`1,543`
1. Detects appliance cycles from a smart plug [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) ☆`1,535`
1. Control Samsung appliances on the local network [mbillow/localthings](https://github.com/mbillow/localthings) ☆`1,527`
1. Example Home Assistant Configs [geekofweek/homeassistant](https://github.com/geekofweek/homeassistant) ☆`1,492`
1. Importable automation blueprints, maintained as a set [EPMatt/awesome-ha-blueprints](https://github.com/EPMatt/awesome-ha-blueprints) ☆`1,485`
1. Conversation agent that controls devices [jekalmin/extended_openai_conversation](https://github.com/jekalmin/extended_openai_conversation) ☆`1,465`
1. UI for facial recognition training [jakowenko/double-take](https://github.com/jakowenko/double-take) ☆`1,448`
1. Cloud map [PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) ☆`1,439`
1. Integration to manage Eufy Security devices as cameras, home [fuatakgun/eufy_security](https://github.com/fuatakgun/eufy_security) ☆`1,415`
1. Minimal mobile-first dashboard [Clooos/Home-Assistant-Mobile-First](https://github.com/Clooos/Home-Assistant-Mobile-First) ☆`1,395`
1. 3D floor plan you draw and control [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) ☆`1,372`
1. Calendar card with four layouts and a visual editor [alexpfau/calendar-card-pro](https://github.com/alexpfau/calendar-card-pro) ☆`1,353`
1. SmartThinQ LG devices [ollo69/ha-smartthinq-sensors](https://github.com/ollo69/ha-smartthinq-sensors) ☆`1,335`
1. Frigate integration for Home Assistant [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) ☆`1,325`
1. Full featured Thermostat: presets, window, motion [jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat) ☆`1,323`
1. Battery state card for Home Assistant [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) ☆`1,299`
1. Links multiple home-assistant instances [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) ☆`1,297`
1. HA Lovelace card for control of scheduler entities [nielsfaber/scheduler-card](https://github.com/nielsfaber/scheduler-card) ☆`1,294`
1. The power of energy measurements in your house [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) ☆`1,284`
1. Vacuum cleaner card for Home Assistant Lovelace UI [denysdovhan/vacuum-card](https://github.com/denysdovhan/vacuum-card) ☆`1,275`
1. Haier smart home appliances [banto6/haier](https://github.com/banto6/haier) ☆`1,268`
1. Get more control over the placement of cards. [thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card) ☆`1,266`
1. A comprehensive camera card for Home Assistant [dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card) ☆`1,239`
1. Integration to provide battery details of devices [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) ☆`1,237`
1. Power distribution card inspired by the official Energy [flixlix/power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus) ☆`1,227`
1. Python automations, with state bound to variables [custom-components/pyscript](https://github.com/custom-components/pyscript) ☆`1,202`
1. OpenID Connect authentication provider [christiaangoossens/hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth) ☆`1,199`
1. Visual editor for ESPHome displays [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) ☆`1,171`
1. Home Assistant integration for Anker Solix Power devices [thomluther/ha-anker-solix](https://github.com/thomluther/ha-anker-solix) ☆`1,146`
1. Custom brand icons for Home Assistant [elax46/custom-brand-icons](https://github.com/elax46/custom-brand-icons) ☆`1,134`
1. Apple TV, Amazon Fire TV, Chromecast, Homatics, NVIDIA Shield [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote) ☆`1,122`
1. Control devices through Alice or Marusia [dext0r/yandex_smart_home](https://github.com/dext0r/yandex_smart_home) ☆`1,106`
1. Home Assistant Presence Simulation [slashback100/presence_simulation](https://github.com/slashback100/presence_simulation) ☆`1,105`
1. Beautiful and modern Theme [wessamlauf/homeassistant-frosted-glass-themes](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) ☆`1,086`
1. Energy card drawn in 2.5D [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) ☆`1,083`
1. ESPHome component to monitor and control a Jikong Battery [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) ☆`1,066`


---

## 🌱 50 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. (HACS) integration for Hella's ONYX.CENTER [muhlba91/onyx-homeassistant-integration](https://github.com/muhlba91/onyx-homeassistant-integration) ☆`13`
1. Displays downloads information provided by the MyJDownloader [Nyaran/myjdownloader-card](https://github.com/Nyaran/myjdownloader-card) ☆`14`
1. SIP phone component for ESPHome and ESP32: SIP/SDP/RTP [n-IA-hane/esphome-voip-stack](https://github.com/n-IA-hane/esphome-voip-stack) ☆`14`
1. HIQ-Home Integration for Home Assistant HACS Store [killer0071234/ha-hiq](https://github.com/killer0071234/ha-hiq) ☆`6`
1. ESPHome component MQ sensor [ananyevgv/esphome-components](https://github.com/ananyevgv/esphome-components) ☆`6`
1. Som Energia for Home Assistant [hectorespert/som-energia-hass](https://github.com/hectorespert/som-energia-hass) ☆`10`
1. QuestDB State Storage (QSS) store entity states inside a QuestDB. [CM000n/qss](https://github.com/CM000n/qss) ☆`12`
1. Home Assistant custom component for GCE Ecodevices RT2 [pcourbin/ecodevices_rt2](https://github.com/pcourbin/ecodevices_rt2) ☆`11`
1. Components reads statistics from a The Things [cyberjunky/home-assistant-ttn_gateway](https://github.com/cyberjunky/home-assistant-ttn_gateway) ☆`2`
1. Reads and displays the boiler status values [cyberjunky/home-assistant-toon_boilerstatus](https://github.com/cyberjunky/home-assistant-toon_boilerstatus) ☆`14`
1. ESPHome: Dynamic 'on-time' component [hostcc/esphome-component-dynamic-on-time](https://github.com/hostcc/esphome-component-dynamic-on-time) ☆`9`
1. ESPHome component for Omron Bluetooth blood pressure monitors [dzikus/esphome-omron](https://github.com/dzikus/esphome-omron) ☆`4`
1. Integration for XY Screens, See Max (and others?) [rrooggiieerr/homeassistant-xyscreens](https://github.com/rrooggiieerr/homeassistant-xyscreens) ☆`6`
1. Provides realtime catalan beach & bathing data from gencat [tamaygz/ha-catalunya-beaches](https://github.com/tamaygz/ha-catalunya-beaches) ☆`1`
1. ESPHome external components: Itho ventilation, MiLight/MiBoxer [hencou/esphome_components](https://github.com/hencou/esphome_components) ☆`1`
1. Integration for Senertec energy units. [Kleinrotti/hass-senertec](https://github.com/Kleinrotti/hass-senertec) ☆`3`
1. Add-on: Bridge Clipsal C-Bus lighting systems [dougrathbone/cgateweb-homeassistant](https://github.com/dougrathbone/cgateweb-homeassistant) ☆`6`
1. Custom entity rows that prevent users from unlocking a lock [frozenwizard/onlylocklock](https://github.com/frozenwizard/onlylocklock) ☆`4`
1. Simple clock widget using Japanese Kanji for date [sopelj/lovelace-kanji-clock-card](https://github.com/sopelj/lovelace-kanji-clock-card) ☆`4`
1. ESPHome component for Oclean toothbrushes: battery, dock state [dzikus/esphome-oclean](https://github.com/dzikus/esphome-oclean) ☆`2`
1. Provides sensors for multiple wind turbines [jobvk/Home-Assistant-Windcentrale](https://github.com/jobvk/Home-Assistant-Windcentrale) ☆`14`
1. Feed recently added tv shows and movies to the "Upcoming [boralyl/kodi-recently-added](https://github.com/boralyl/kodi-recently-added) ☆`13`
1. Component for fuel prices from United Consumers [metbril/home-assistant-brandstofprijzen](https://github.com/metbril/home-assistant-brandstofprijzen) ☆`10`
1. Custom component for Sentiotec sauna controller [astrandb/sentio](https://github.com/astrandb/sentio) ☆`4`
1. EDIN+ Home Assistant Integration [sftgunner/edinplus-integration](https://github.com/sftgunner/edinplus-integration) ☆`7`
1. Custom Home Assistant integration for G90 security systems [hostcc/hass-gs-alarm](https://github.com/hostcc/hass-gs-alarm) ☆`7`
1. ESPHome external component for electric scooters built around [dzikus/esphome-xbot](https://github.com/dzikus/esphome-xbot) ☆`1`
1. ESPHome component for Fiido ebikes: battery telemetry plus [dzikus/esphome-fiido-bms](https://github.com/dzikus/esphome-fiido-bms) ☆`6`
1. Integration for IRTrans Ethernet devices (LAN DB) [schwarzenbergf/irtrans](https://github.com/schwarzenbergf/irtrans) ☆`7`
1. Home Assistant integration for the Tekmar Gateway 482 [WillCodeForCats/tekmar-482](https://github.com/WillCodeForCats/tekmar-482) ☆`11`
1. Allowing to search in the libraries of kodi [jtbgroup/kodi-search-card](https://github.com/jtbgroup/kodi-search-card) ☆`13`
1. External components for ESPHome [andrewjswan/esphome-components](https://github.com/andrewjswan/esphome-components) ☆`4`
1. Custom ESPHome Adaptive lighting external component. [mdvorak/esphome-adaptive-lighting](https://github.com/mdvorak/esphome-adaptive-lighting) ☆`11`
1. LeLight integration for Home Assistant [v1ack/lelight](https://github.com/v1ack/lelight) ☆`11`
1. Mastertherm Component, to communicate and control heat [sHedC/homeassistant-mastertherm](https://github.com/sHedC/homeassistant-mastertherm) ☆`7`
1. A simple lovelace multiline text input card [faeibson/lovelace-multiline-text-input-card](https://github.com/faeibson/lovelace-multiline-text-input-card) ☆`15`
1. WillyWeather forecast for Australia [safepay/willyweather-forecast-home-assistant](https://github.com/safepay/willyweather-forecast-home-assistant) ☆`5`
1. Integration that provides tides info [Danieldiazi/homeassistant-meteogalicia_tides](https://github.com/Danieldiazi/homeassistant-meteogalicia_tides) ☆`4`
1. Telnet server implementation for ESPHome that implements [RoboMagus/esphome-telnet-server](https://github.com/RoboMagus/esphome-telnet-server) ☆`3`
1. HACS component to control a Paul Novus 300 ventilation system [BenPru/novus300_Rs485](https://github.com/BenPru/novus300_Rs485) ☆`8`
1. ESPHome external component: AirPlay 1 (RAOP) receiver as a media [gheine/esphome-airplay](https://github.com/gheine/esphome-airplay) ☆`1`
1. Component to monitor Polycom Trio 8800 SIP speakerphones [zacs/ha-polycom_speakerphone](https://github.com/zacs/ha-polycom_speakerphone) ☆`0`
1. Home Assistant integration for Scinan Thermostats [Skarbo/hass-scinan-thermostat](https://github.com/Skarbo/hass-scinan-thermostat) ☆`9`
1. Modern integration for ViVa weather service from Swedish Sjofartsverket [astrandb/viva](https://github.com/astrandb/viva) ☆`8`
1. Component to switch WiFi on/off for Compal CH7465LG modem. [frimtec/hass-compal-wifi](https://github.com/frimtec/hass-compal-wifi) ☆`5`
1. Reads Values from a Emu M-Bus Center and exposes them [redlukas/emu_mbus_center](https://github.com/redlukas/emu_mbus_center) ☆`5`
1. ESPHome component + integration for UART laser [ErdiTech/erdi-lrf-home-assistant](https://github.com/ErdiTech/erdi-lrf-home-assistant) ☆`0`
1. My Theme 'Blue' - with semi-transparent Cards [3ative/3ative-blue-theme](https://github.com/3ative/3ative-blue-theme) ☆`8`
1. Integration for Centrometal Boiler System [9a4gl/hass-centrometal-boiler](https://github.com/9a4gl/hass-centrometal-boiler) ☆`13`
1. PowUnity BikeTrax integration. [basilfx/homeassistant-biketrax](https://github.com/basilfx/homeassistant-biketrax) ☆`9`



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
