# Awesome Home Assistant

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-home-assistant?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-835-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-home-assistant?color=blue)](https://github.com/abordage/awesome-home-assistant/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-611,155-gold)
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

- [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) — My homeassistant addons ☆`2,671`
- [home-assistant/apps](https://github.com/home-assistant/apps) — The official Apps repository for Home Assistant ☆`2,286`
- [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) — Official Zigbee2MQTT Home Assistant add-on ☆`2,046`
- [hassio-addons/repository](https://github.com/hassio-addons/repository) — Home Assistant Community Apps ☆`1,720`
- [homeassistant-apps/app-cloudflared](https://github.com/homeassistant-apps/app-cloudflared) — Remote access without opening ports ☆`1,600`
- [hassio-addons/app-vscode](https://github.com/hassio-addons/app-vscode) — Studio Code Server - Home Assistant Community Apps ☆`698`
- [hassio-addons/app-node-red](https://github.com/hassio-addons/app-node-red) — Node-RED - Home Assistant Community Apps ☆`663`
- [hassio-addons/app-tailscale](https://github.com/hassio-addons/app-tailscale) — Tailscale - Home Assistant Community App ☆`579`
- [hassio-addons/app-adguard-home](https://github.com/hassio-addons/app-adguard-home) — AdGuard Home - Home Assistant Community Apps ☆`566`
- [hassio-addons/app-ssh](https://github.com/hassio-addons/app-ssh) — Advanced SSH & Web Terminal - Home Assistant Community Apps ☆`553`
- [hassio-addons/app-grocy](https://github.com/hassio-addons/app-grocy) — Grocy - Home Assistant Community Apps ☆`466`
- [hassio-addons/app-unifi](https://github.com/hassio-addons/app-unifi) — UniFi Network Application - Home Assistant Community Apps ☆`394`
- [hassio-addons/app-aircast](https://github.com/hassio-addons/app-aircast) — AirCast - Home Assistant Community Apps ☆`412`
- [hassio-addons/app-motioneye](https://github.com/hassio-addons/app-motioneye) — motionEye - Home Assistant Community Apps ☆`340`
- [hassio-addons/app-grafana](https://github.com/hassio-addons/app-grafana) — Grafana - Home Assistant Community Apps ☆`284`
- [hassio-addons/app-spotify-connect](https://github.com/hassio-addons/app-spotify-connect) — Spotify Connect - Home Assistant Community Apps ☆`265`
- [hassio-addons/app-tasmoadmin](https://github.com/hassio-addons/app-tasmoadmin) — TasmoAdmin - Home Assistant Community Apps ☆`262`
- [music-assistant/home-assistant-addon](https://github.com/music-assistant/home-assistant-addon) — Music Assistant add-on ☆`222`
- [hassio-addons/app-influxdb](https://github.com/hassio-addons/app-influxdb) — InfluxDB - Home Assistant Community Apps ☆`205`
- [hassio-addons/app-plex](https://github.com/hassio-addons/app-plex) — Plex Media Server - Home Assistant Community Apps ☆`195`
- [hassio-addons/app-glances](https://github.com/hassio-addons/app-glances) — Glances - Home Assistant Community Apps ☆`194`
- [hassio-addons/app-traccar](https://github.com/hassio-addons/app-traccar) — Traccar - Home Assistant Community Apps ☆`160`
- [hassio-addons/app-airsonos](https://github.com/hassio-addons/app-airsonos) — AirSonos - Home Assistant Community Apps ☆`123`
- [crowdsecurity/home-assistant-addons](https://github.com/crowdsecurity/home-assistant-addons) — Home Assistant Crowdsec Addons ☆`100`
- [hassio-addons/app-jupyterlab](https://github.com/hassio-addons/app-jupyterlab) — JupyterLab - Home Assistant Community Apps ☆`71`
- [hassio-addons/app-tor](https://github.com/hassio-addons/app-tor) — Tor - Home Assistant Community Apps ☆`63`
- [hassio-addons/app-tautulli](https://github.com/hassio-addons/app-tautulli) — Tautulli - Home Assistant Community Add-ons ☆`46`
## AppDaemon


<a id="appdaemon--lighting"></a>
**Lighting**

- [NiklasReiche/ad-spotify-mood-lights-sync](https://github.com/NiklasReiche/ad-spotify-mood-lights-sync) — AppDaemon app that synchronizes rgb lights ☆`46`

<a id="appdaemon--other"></a>
**Other**

- [AppDaemon/appdaemon](https://github.com/AppDaemon/appdaemon) — Python Apps for Home Automation ☆`970`
- [joBr99/nspanel-lovelace-ui](https://github.com/joBr99/nspanel-lovelace-ui) — NSPanel firmware styled like a dashboard ☆`997`
- [xaviml/controllerx](https://github.com/xaviml/controllerx) — Create controller-based automations with ease to control your home ☆`372`
- [xaf/qolsysgw](https://github.com/xaf/qolsysgw) — Qolsys IQ Panel 2+ gateway to an Home Assistant Alarm Control Panel ☆`222`
- [UbhiTS/ad-alexatalkingclock](https://github.com/UbhiTS/ad-alexatalkingclock) — Alexa (or other Smart Speakers) tell you the time ☆`41`
## Automations


<a id="automations--blueprints"></a>
**Blueprints**

- [EPMatt/awesome-ha-blueprints](https://github.com/EPMatt/awesome-ha-blueprints) — curated collection of automation blueprints. ☆`1,484`
- [hvorragend/ha-blueprints](https://github.com/hvorragend/ha-blueprints) — Blueprint that automates window covers ☆`179`

<a id="automations--runtimes"></a>
**Runtimes**

- [custom-components/pyscript](https://github.com/custom-components/pyscript) — Pyscript adds rich Python scripting to HASS ☆`1,201`
- [nielsfaber/scheduler-component](https://github.com/nielsfaber/scheduler-component) — HA that enables the creation of scheduler entities ☆`936`
- [zachowj/hass-node-red](https://github.com/zachowj/hass-node-red) — Companion component for Node-RED ☆`591`
## Clients

- [home-assistant/android](https://github.com/home-assistant/android) — Home Assistant Companion for Android ☆`4,112`
- [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite) — Turns an Android device into a kiosk ☆`3,226`
- [home-assistant/iOS](https://github.com/home-assistant/iOS) — Home Assistant for Apple platforms ☆`2,438`
- [leukipp/touchkio](https://github.com/leukipp/touchkio) — Touch panel kiosk for a Linux device ☆`1,720`
- [cgiesche/streamdeck-homeassistant](https://github.com/cgiesche/streamdeck-homeassistant) — Control devices from a Stream Deck ☆`1,066`
- [msp1974/ViewAssist_Companion_App](https://github.com/msp1974/ViewAssist_Companion_App) — Android app and integration to support the View ☆`556`
- [Robertg761/HA-Desktop-Widget](https://github.com/Robertg761/HA-Desktop-Widget) — Free, open-source desktop app and widget for Windows ☆`112`
## Dashboards


<a id="dashboards--calendar"></a>
**Calendar**

- [alexpfau/calendar-card-pro](https://github.com/alexpfau/calendar-card-pro) — sleek and highly customizable calendar card ☆`1,353`
- [totaldebug/atomic-calendar-revive](https://github.com/totaldebug/atomic-calendar-revive) — advanced calendar card. ☆`691`
- [FamousWolf/week-planner-card](https://github.com/FamousWolf/week-planner-card) — Custom card displaying a responsive overview ☆`529`
- [idaho/hassio-trash-card](https://github.com/idaho/hassio-trash-card) — TrashCard - indicates what type of trash will be picked ☆`391`
- [superdingo101/daylight-calendar-card](https://github.com/superdingo101/daylight-calendar-card) — A beautiful, custom Home Assistant calendar card ☆`310`

<a id="dashboards--cameras"></a>
**Cameras**

- [dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card) — A comprehensive camera card for Home Assistant ☆`1,238`
- [twrecked/lovelace-hass-aarlo](https://github.com/twrecked/lovelace-hass-aarlo) — Advanced camera glance card for the AArlo integration. ☆`76`

<a id="dashboards--cards"></a>
**Cards**

- [thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities) — Automatically populate the entities-list of cards ☆`1,848`
- [nielsfaber/scheduler-card](https://github.com/nielsfaber/scheduler-card) — HA Lovelace card for control of scheduler entities ☆`1,294`
- [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) — Energy card drawn in 2.5D ☆`1,083`
- [rejuvenate/lovelace-horizon-card](https://github.com/rejuvenate/lovelace-horizon-card) — Sun Card successor: Visualize the position of the Sun ☆`695`
- [zanna-37/hass-swipe-navigation](https://github.com/zanna-37/hass-swipe-navigation) — Swipe through Home Assistant Dashboard views on mobile. ☆`590`
- [iantrich/config-template-card](https://github.com/iantrich/config-template-card) — Templatable Lovelace Configurations ☆`576`
- [Olen/lovelace-flower-card](https://github.com/Olen/lovelace-flower-card) — Lovelace Flower Card to match the custom plant integration ☆`526`
- [thomasloven/lovelace-state-switch](https://github.com/thomasloven/lovelace-state-switch) — Dynamically replace cards depending on occasion ☆`480`
- [TECH7Fox/sipcore-hass-integration](https://github.com/TECH7Fox/sipcore-hass-integration) — A SIP client inside home assistant! ☆`340`
- [iantrich/restriction-card](https://github.com/iantrich/restriction-card) — Apply restrictions to Lovelace cards ☆`327`
- [dylandoamaral/uptime-card](https://github.com/dylandoamaral/uptime-card) — Minimalistic uptime card for Home Assistant Lovelace UI ☆`342`
- [custom-cards/flex-table-card](https://github.com/custom-cards/flex-table-card) — Table card with flexible columns and rows ☆`286`
- [brunosabot/streamline-card](https://github.com/brunosabot/streamline-card) — Streamline your configuration with with a card template ☆`279`
- [marcokreeft87/formulaone-card](https://github.com/marcokreeft87/formulaone-card) — Present the data of Formula One in a pretty way ☆`256`
- [tomvanswam/compass-card](https://github.com/tomvanswam/compass-card) — card that shows a directional indicator on a compass ☆`247`
- [Sian-Lee-SA/honeycomb-menu](https://github.com/Sian-Lee-SA/honeycomb-menu) — Honeycomb menu is a module (not a card) that can be applied ☆`231`
- [thomasloven/hass-lovelace_gen](https://github.com/thomasloven/hass-lovelace_gen) — Improve the lovelace yaml parser for Home Assistant ☆`242`
- [royto/logbook-card](https://github.com/royto/logbook-card) — Logbook card for Home Assistant UI Lovelace ☆`231`
- [nielsfaber/alarmo-card](https://github.com/nielsfaber/alarmo-card) — Home Assistant card for controlling the Alarmo component ☆`201`
- [Mariusthvdb/custom-ui](https://github.com/Mariusthvdb/custom-ui) — Add templates and icon_color to Home Assistant UI ☆`166`
- [iantrich/list-card](https://github.com/iantrich/list-card) — Display sensor list data in a table ☆`155`
- [junalmeida/homeassistant-minimalistic-area-card](https://github.com/junalmeida/homeassistant-minimalistic-area-card) — minimalistic area card with sensors ☆`144`
- [jcwillox/lovelace-canary](https://github.com/jcwillox/lovelace-canary) — Adds many useful extensions to, such as templating secondary ☆`132`
- [vasqued2/ha-teamtracker-card](https://github.com/vasqued2/ha-teamtracker-card) — Live scores for tracked teams ☆`146`
- [dnguyen800/air-visual-card](https://github.com/dnguyen800/air-visual-card) — card showing air quality data from airvisual.com ☆`111`
- [junkfix/numberbox-card](https://github.com/junkfix/numberbox-card) — Replace input_number sliders with plus and minus buttons ☆`134`
- [postlund/search-card](https://github.com/postlund/search-card) — Quickly search for entities from a Lovelace card. ☆`128`
- [iantrich/text-divider-row](https://github.com/iantrich/text-divider-row) — Text Divider Row ☆`108`
- [PiotrMachowski/Home-Assistant-Lovelace-Local-Conditional-card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-Local-Conditional-card) — Shows or hides a card ☆`126`
- [junkfix/config-editor-card](https://github.com/junkfix/config-editor-card) — Home Assistant Configuration Files Editor for Lovelace ☆`102`
- [swingerman/lovelace-fluid-level-background-card](https://github.com/swingerman/lovelace-fluid-level-background-card) — wraps any other cards and renders ☆`88`
- [iantrich/radial-menu](https://github.com/iantrich/radial-menu) — Radial Menu Element ☆`69`
- [bernikr/lovelace-notify-card](https://github.com/bernikr/lovelace-notify-card) — Send notifications directly from the dashboard ☆`64`
- [custom-cards/group-element](https://github.com/custom-cards/group-element) — group element for picture-elements with dynamic toggle ☆`65`
- [dimagoltsman/refreshable-picture-card](https://github.com/dimagoltsman/refreshable-picture-card) — a refreshable picture card for HACS ☆`42`
- [ljmerza/tracking-number-card](https://github.com/ljmerza/tracking-number-card) — Show Tracking Numbers from the Email Sensor ☆`40`
- [fineemb/lovelace-fan-xiaomi](https://github.com/fineemb/lovelace-fan-xiaomi) — Xiaomi Smartmi Fan Lovelace card for HASS/Home Assistant. ☆`41`
- [daredoes/linked-lovelace-ui](https://github.com/daredoes/linked-lovelace-ui) — Create cards that can be re-used, updated, and handle ☆`34`
- [amaximus/transmission-card](https://github.com/amaximus/transmission-card) — Custom Transmission card for Home Assistant/Lovelace ☆`42`
- [a-p-z/datetime-card](https://github.com/a-p-z/datetime-card) — Days between a date and today ☆`23`
- [Anonym-tsk/lovelace-starline-card](https://github.com/Anonym-tsk/lovelace-starline-card) — StarLine custom card for Home Assistant ☆`38`
- [mathoudebine/homeassistant-browser-control-card](https://github.com/mathoudebine/homeassistant-browser-control-card) — Control your browser from a card: full ☆`27`
- [hasl-sensor/lovelace-hasl-departure-card](https://github.com/hasl-sensor/lovelace-hasl-departure-card) — Lovelace Departure Card for the HASL Platform ☆`24`
- [rgc99/irrigation-unlimited-card](https://github.com/rgc99/irrigation-unlimited-card) — companion card for the Irrigation Unlimited integration ☆`23`
- [amaximus/bkk-stop-card](https://github.com/amaximus/bkk-stop-card) — Custom card for Budapest Public Transportation ☆`17`

<a id="dashboards--charts"></a>
**Charts**

- [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card) — Minimalistic graph card for Home Assistant Lovelace UI ☆`3,929`
- [dbuezas/lovelace-plotly-graph-card](https://github.com/dbuezas/lovelace-plotly-graph-card) — Highly customisable card to plot interactive graphs ☆`717`
- [MindFreeze/ha-sankey-chart](https://github.com/MindFreeze/ha-sankey-chart) — card to display a sankey chart. For example for power ☆`687`
- [rianadon/timer-bar-card](https://github.com/rianadon/timer-bar-card) — A progress bar display for Home Assistant timers ☆`614`
- [mlamberts78/weather-chart-card](https://github.com/mlamberts78/weather-chart-card) — Custom weather card with charts. ☆`461`
- [AmoebeLabs/flex-horseshoe-card](https://github.com/AmoebeLabs/flex-horseshoe-card) — Flexible Horseshoe card. A card with a user definable ☆`402`
- [selvalt7/modern-circular-gauge](https://github.com/selvalt7/modern-circular-gauge) — Modern circular gauge card for Home Assistant ☆`290`
- [cdelaet/sensor-bar-card-plus](https://github.com/cdelaet/sensor-bar-card-plus) — Customizable sensor bars and gauges dashboards and Tile ☆`112`
- [Makin-Things/bom-radar-card](https://github.com/Makin-Things/bom-radar-card) — rain radar card using the new tiled images ☆`122`
- [aex351/home-assistant-neerslag-card](https://github.com/aex351/home-assistant-neerslag-card) — Display Buienalarm and/or Buienradar data ☆`38`

<a id="dashboards--climate"></a>
**Climate**

- [ciotlosm/lovelace-thermostat-dark-card](https://github.com/ciotlosm/lovelace-thermostat-dark-card) — Thermostat card with a round and black feel ☆`748`
- [KartoffelToby/better-thermostat-ui-card](https://github.com/KartoffelToby/better-thermostat-ui-card) — better thermostat based on better_thermostat ☆`392`
- [denysdovhan/purifier-card](https://github.com/denysdovhan/purifier-card) — Air Purifier card for Home Assistant Lovelace UI ☆`345`
- [artem-sedykh/mini-climate-card](https://github.com/artem-sedykh/mini-climate-card) — Minimalistic climate card ☆`326`
- [artem-sedykh/mini-humidifier](https://github.com/artem-sedykh/mini-humidifier) — Minimalistic humidifier card ☆`163`
- [fineemb/lovelace-thermostat-card](https://github.com/fineemb/lovelace-thermostat-card) — Thermostat Lovelace card ☆`127`

<a id="dashboards--covers"></a>
**Covers**

- [konnectedvn/lovelace-vertical-slider-cover-card](https://github.com/konnectedvn/lovelace-vertical-slider-cover-card) — Cover card with homekit style vertical ☆`57`
- [finity69x2/cover-position-preset-row](https://github.com/finity69x2/cover-position-preset-row) — Plug-in that provides an easy means to set 3 fixed ☆`30`

<a id="dashboards--energy"></a>
**Energy**

- [flixlix/power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus) — power distribution card inspired by the official Energy ☆`1,227`
- [JonahKr/power-distribution-card](https://github.com/JonahKr/power-distribution-card) — A Lovelace Card for visualizing power distributions. ☆`242`
- [danimart1991/pvpc-hourly-pricing-card](https://github.com/danimart1991/pvpc-hourly-pricing-card) — use with Spain electricity hourly pricing (PVPC) ☆`112`
- [lozzd/octopus-energy-rates-card](https://github.com/lozzd/octopus-energy-rates-card) — card displays the Octopus Energy rate prices ☆`103`
- [Sese-Schneider/ha-energy-overview-card](https://github.com/Sese-Schneider/ha-energy-overview-card) — simple card which displays energy usage details ☆`63`
- [saniho/content-card-linky](https://github.com/saniho/content-card-linky) — cardLinky comptatible with sensor apiEnedis ☆`68`

<a id="dashboards--frameworks"></a>
**Frameworks**

- [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) — Build a beautiful Home Assistant dashboard easily ☆`5,315`
- [Clooos/Bubble-Card](https://github.com/Clooos/Bubble-Card) — Bubble Card is a minimalist and customizable card collection ☆`4,779`
- [matt8707/ha-fusion](https://github.com/matt8707/ha-fusion) — Modern, fast custom dashboard ☆`3,022`
- [custom-cards/button-card](https://github.com/custom-cards/button-card) — Lovelace button-card for home assistant ☆`2,544`
- [UI-Lovelace-Minimalist/UI](https://github.com/UI-Lovelace-Minimalist/UI) — UI-Lovelace-Minimalist is a "theme" for HomeAssistant ☆`2,100`
- [dwainscheeren/dwains-lovelace-dashboard](https://github.com/dwainscheeren/dwains-lovelace-dashboard) — fully auto generating UI dashboard ☆`2,091`
- [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) — Control devices by mapping them onto an SVG ☆`1,667`
- [Clooos/Home-Assistant-Mobile-First](https://github.com/Clooos/Home-Assistant-Mobile-First) — Minimal mobile-first dashboard ☆`1,395`
- [DigiLive/mushroom-strategy](https://github.com/DigiLive/mushroom-strategy) — strategy to automatically generate a dashboard ☆`673`
- [TheRealSimon42/simon42-dashboard-strategy](https://github.com/TheRealSimon42/simon42-dashboard-strategy) — Builds dashboards from your areas ☆`306`
- [willsanderson/Hemma](https://github.com/willsanderson/Hemma) — Dashboard edited in a graphical UI ☆`297`

<a id="dashboards--icons"></a>
**Icons**

- [elax46/custom-brand-icons](https://github.com/elax46/custom-brand-icons) — Custom brand icons for Home Assistant ☆`1,134`
- [marcokreeft87/room-card](https://github.com/marcokreeft87/room-card) — Show multiple entity states, attributes and icons in a single ☆`321`
- [francois-le-ko4la/lovelace-entity-progress-card](https://github.com/francois-le-ko4la/lovelace-entity-progress-card) — Entity progress card ☆`293`
- [menahishayan/HomeAssistant-Cupertino-Icons](https://github.com/menahishayan/HomeAssistant-Cupertino-Icons) — Apple SF Symbols icons ! (6000+ icons) ☆`230`
- [hulkhaugen/hass-bha-icons](https://github.com/hulkhaugen/hass-bha-icons) — Additional icons to accompany the MDI icons ☆`181`
- [iswitch/ha-yandex-icons](https://github.com/iswitch/ha-yandex-icons) — Icons for Yandex devices ☆`80`

<a id="dashboards--kiosk"></a>
**Kiosk**

- [j-a-n/lovelace-wallpanel](https://github.com/j-a-n/lovelace-wallpanel) — Wall panel mode and photo screensaver for your Dashboards ☆`896`
- [NemesisRE/kiosk-mode](https://github.com/NemesisRE/kiosk-mode) — Hides the Home Assistant header and/or sidebar ☆`852`
- [knoop7/Ava-Pro](https://github.com/knoop7/Ava-Pro) — Voice-first kiosk for Android ☆`617`

<a id="dashboards--layout"></a>
**Layout**

- [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) — Add CSS styles to (almost) any lovelace card ☆`1,871`
- [thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card) — Get more control over the placement of cards. ☆`1,267`
- [ofekashery/vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card) — Card: Group multiple cards into a single sleek card. ☆`993`
- [pkissling/clock-weather-card](https://github.com/pkissling/clock-weather-card) — iOS-inspired clock and weather card, with animated icons ☆`933`
- [joseluis9595/lovelace-navbar-card](https://github.com/joseluis9595/lovelace-navbar-card) — Bottom nav on phones, side nav on desktop ☆`898`
- [thomasloven/lovelace-fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row) — foldable row for entities card, containing other ☆`707`
- [DBuit/sidebar-card](https://github.com/DBuit/sidebar-card) — Adds a configurable sidebar to every dashboard page ☆`501`
- [slipx06/sunsynk-power-flow-card](https://github.com/slipx06/sunsynk-power-flow-card) — Sunsynk inverter power-flow card ☆`410`
- [decompil3d/lovelace-hourly-weather](https://github.com/decompil3d/lovelace-hourly-weather) — Hourly weather card ☆`411`
- [Alia5/lovelace-expander-card](https://github.com/Alia5/lovelace-expander-card) — Expander card for HomeAssistant ☆`423`
- [elchininet/custom-sidebar](https://github.com/elchininet/custom-sidebar) — Per-user sidebar for dashboards ☆`309`
- [kinghat/tabbed-card](https://github.com/kinghat/tabbed-card) — utilizes tabs to segregate individual cards. ☆`192`
- [ben8p/lovelace-tab-redirect-card](https://github.com/ben8p/lovelace-tab-redirect-card) — Redirects a dashboard view based on entity state ☆`28`

<a id="dashboards--lighting"></a>
**Lighting**

- [bokub/rgb-light-card](https://github.com/bokub/rgb-light-card) — A Home Assistant card for RGB lights ☆`582`
- [Gh61/lovelace-hue-like-light-card](https://github.com/Gh61/lovelace-hue-like-light-card) — provides a Hue-like way to control your lights. ☆`396`
- [arallsopp/hass-hue-icons](https://github.com/arallsopp/hass-hue-icons) — Additional vector icons to model Philips Hue bulbs ☆`401`
- [ljmerza/light-entity-card](https://github.com/ljmerza/light-entity-card) — Control any light or switch entity ☆`289`
- [nicufarmache/lovelace-big-slider-card](https://github.com/nicufarmache/lovelace-big-slider-card) — A card with a big slider for Home Assistant ☆`104`
- [finity69x2/light-brightness-preset-row](https://github.com/finity69x2/light-brightness-preset-row) — Three brightness presets for dimmable lights ☆`37`

<a id="dashboards--maps"></a>
**Maps**

- [PiotrMachowski/lovelace-xiaomi-vacuum-map-card](https://github.com/PiotrMachowski/lovelace-xiaomi-vacuum-map-card) — Controls map-based robot vacuums ☆`1,965`
- [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) — 3D floor plan you draw and control ☆`1,372`
- [nicosandller/easy-floorplan](https://github.com/nicosandller/easy-floorplan) — Floorplan card with a drag-and-drop editor ☆`710`
- [azuwis/zigbee2mqtt-networkmap](https://github.com/azuwis/zigbee2mqtt-networkmap) — show Zigbee2mqtt network map ☆`340`
- [nathan-gs/ha-map-card](https://github.com/nathan-gs/ha-map-card) — A Map Card for Home Assistant ☆`142`
- [fineemb/lovelace-cn-map-card](https://github.com/fineemb/lovelace-cn-map-card) — Amap map card, a remake of the official map card ☆`52`

<a id="dashboards--media"></a>
**Media**

- [kalkih/mini-media-player](https://github.com/kalkih/mini-media-player) — Minimalistic media card for Home Assistant Lovelace UI ☆`1,736`
- [Nerwyn/universal-remote-card](https://github.com/Nerwyn/universal-remote-card) — completely customizable universal remote card ☆`642`
- [punxaphil/custom-sonos-card](https://github.com/punxaphil/custom-sonos-card) — Home Assistant custom lovelace sonos card ☆`334`
- [JurajNyiri/PlexMeetsHomeAssistant](https://github.com/JurajNyiri/PlexMeetsHomeAssistant) — integrates plex and makes it possible to launch ☆`153`

<a id="dashboards--remotes"></a>
**Remotes**

- [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote) — Apple TV, Amazon Fire TV, Chromecast, Homatics, NVIDIA Shield ☆`1,121`
- [madmicio/LG-WebOS-Remote-Control](https://github.com/madmicio/LG-WebOS-Remote-Control) — Remote Control for LG TV WebOS ☆`602`
- [dimagoltsman/generic-remote-control-card](https://github.com/dimagoltsman/generic-remote-control-card) — Generic Remote control card for HACS ☆`104`

<a id="dashboards--status"></a>
**Status**

- [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) — Battery state card for Home Assistant ☆`1,299`
- [benct/lovelace-multiple-entity-row](https://github.com/benct/lovelace-multiple-entity-row) — Show multiple entity states and attributes ☆`959`
- [thomasloven/lovelace-slider-entity-row](https://github.com/thomasloven/lovelace-slider-entity-row) — Add sliders to entity cards ☆`930`
- [Nerwyn/custom-card-features](https://github.com/Nerwyn/custom-card-features) — custom features for tile cards and more ☆`457`
- [jcwillox/lovelace-paper-buttons-row](https://github.com/jcwillox/lovelace-paper-buttons-row) — Adds highly configurable buttons that use actions ☆`370`
- [ngocjohn/vehicle-status-card](https://github.com/ngocjohn/vehicle-status-card) — Lovelace custom card for tracking Vehicle status ☆`314`
- [AnthonMS/my-cards](https://github.com/AnthonMS/my-cards) — Slider and button cards ☆`174`
- [Savjee/button-text-card](https://github.com/Savjee/button-text-card) — Custom, "neumorphism" Lovelace card ☆`131`
- [rianadon/opensprinkler-card](https://github.com/rianadon/opensprinkler-card) — Home Assistant card for collecting OpenSprinkler status ☆`88`
- [finity69x2/fan-percent-button-row](https://github.com/finity69x2/fan-percent-button-row) — Frontend plugin to control fans using percent values ☆`40`
- [maxwroc/github-flexi-card](https://github.com/maxwroc/github-flexi-card) — Github stats card for Home Assistant ☆`33`
- [finity69x2/binary-control-button-row](https://github.com/finity69x2/binary-control-button-row) — Provides a customizable button row ☆`26`
- [finity69x2/fan-mode-button-row](https://github.com/finity69x2/fan-mode-button-row) — Frontend plugin to control fans using preset modes ☆`18`

<a id="dashboards--themes"></a>
**Themes**

- [basnijholt/lovelace-ios-themes](https://github.com/basnijholt/lovelace-ios-themes) — Themes inspired by iOS Dark and Light Mode ☆`892`
- [qiz-li/lovelace-soft-ui](https://github.com/qiz-li/lovelace-soft-ui) — Neumorphic theme for Home Assistant Lovelace ☆`892`
- [th3jesta/ha-lcars](https://github.com/th3jesta/ha-lcars) — LCARS theme for Home Assistant ☆`617`
- [acosta290/fluvy](https://github.com/acosta290/fluvy) — Theme and cards in light and dark palettes ☆`534`
- [catppuccin/home-assistant](https://github.com/catppuccin/home-assistant) — Soothing pastel theme for Home Assistant ☆`522`
- [Nerwyn/material-you-theme](https://github.com/Nerwyn/material-you-theme) — Material Design 3 Theme for Home Assistant ☆`490`
- [TilmanGriesel/graphite](https://github.com/TilmanGriesel/graphite) — A Calm and Clean Theme for Home Assistant ☆`483`
- [Nezz/homeassistant-visionos-theme](https://github.com/Nezz/homeassistant-visionos-theme) — Theme inspired by visionOS for Home Assistant ☆`453`
- [aFFekopp/noctis](https://github.com/aFFekopp/noctis) — Dark Blue Theme for Home Assistant ☆`314`
- [piitaya/lovelace-mushroom-themes](https://github.com/piitaya/lovelace-mushroom-themes) — Additional themes for Lovelace Mushroom Cards ☆`313`
- [bbbenji/synthwave-hass](https://github.com/bbbenji/synthwave-hass) — Synthwave inspired theme for Home Assistant ☆`208`
- [seangreen2/slate_theme](https://github.com/seangreen2/slate_theme) — A Dark Theme for Home Assistant ☆`142`
- [Nihvel/your_name](https://github.com/Nihvel/your_name) — theme - A dark, electric blue theme that reminds the movie Your Name. ☆`61`
- [flejz/hass-cyberpunk-2077-theme](https://github.com/flejz/hass-cyberpunk-2077-theme) — Cyberpunk 2077 GUI inspied Home Assistant theme ☆`74`
- [home-assistant-community-themes/midnight](https://github.com/home-assistant-community-themes/midnight) — Midnight theme for Home Assistant ☆`55`
- [coltondick/nordic-theme-main](https://github.com/coltondick/nordic-theme-main) — Nordic-inspired light and dark themes with blue variants. ☆`45`
- [wowgamr/animated-weather-card](https://github.com/wowgamr/animated-weather-card) — Animated icons for default Home Assistant weather card ☆`30`
- [JOHLC/transparentblue](https://github.com/JOHLC/transparentblue) — Transparent Blue is a sleek, modern theme featuring a transparent ☆`33`
- [robinwittebol/whatsapp-theme](https://github.com/robinwittebol/whatsapp-theme) — Home Assistant theme based on Whatsapp's colors ☆`18`

<a id="dashboards--vacuums"></a>
**Vacuums**

- [denysdovhan/vacuum-card](https://github.com/denysdovhan/vacuum-card) — Vacuum cleaner card for Home Assistant Lovelace UI ☆`1,275`

<a id="dashboards--weather"></a>
**Weather**

- [jpettitt/weather-radar-card](https://github.com/jpettitt/weather-radar-card) — Animated weather radar: RainViewer, NOAA and DWD radar ☆`480`
- [r-renato/ha-card-weather-conditions](https://github.com/r-renato/ha-card-weather-conditions) — Weather condition card. ☆`299`
- [MrBartusek/MeteoalarmCard](https://github.com/MrBartusek/MeteoalarmCard) — Meteoalarm, Meteo-France and DWD severe weather warnings ☆`169`
- [fineemb/lovelace-colorfulclouds-weather-card](https://github.com/fineemb/lovelace-colorfulclouds-weather-card) — Card for the ColorfulClouds weather ☆`123`
- [hacf-fr/lovelace-meteofrance-weather-card](https://github.com/hacf-fr/lovelace-meteofrance-weather-card) — Carte dediee a l'integration Meteo-France ☆`92`
- [mawinkler/astroweather-card](https://github.com/mawinkler/astroweather-card) — Lovalace Card for the AstroWeather Integration ☆`40`
- [tomasrudh/analogclock](https://github.com/tomasrudh/analogclock) — An analog clock for Home Assistant Lovelace ☆`28`
## ESPHome


<a id="esphome--appliances"></a>
**Appliances**

- [yoziru/esphome-tesla-ble](https://github.com/yoziru/esphome-tesla-ble) — Interact with Tesla vehicles over BLE using ESPHome ☆`376`
- [TillFleisch/ESPHome-Philips-Smart-Coffee](https://github.com/TillFleisch/ESPHome-Philips-Smart-Coffee) — Philips 2200 and 3200 coffee machines ☆`314`
- [bendikwa/esphome-igrill](https://github.com/bendikwa/esphome-igrill) — ESPHome Custom Component for the iGrill Bluetooth Thermometers ☆`76`

<a id="esphome--bluetooth"></a>
**Bluetooth**

- [esphome/bluetooth-proxies](https://github.com/esphome/bluetooth-proxies) — Tested devices that proxy Bluetooth ☆`373`
- [aronsky/esphome-components](https://github.com/aronsky/esphome-components) — Custom components for ESPHome ☆`100`
- [barrenechea/esphome-config-files](https://github.com/barrenechea/esphome-config-files) — All of my ESPHome configuration files ☆`18`

<a id="esphome--components"></a>
**Components**

- [esphome/esphome](https://github.com/esphome/esphome) — ESPHome is a system to control your ESP32, ESP8266, BK72xx, RP2040 ☆`12,247`
- [slimcdk/esphome-custom-components](https://github.com/slimcdk/esphome-custom-components) — Drivers / components for ESPHome ☆`76`

<a id="esphome--energy"></a>
**Energy**

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) — ESPHome component to monitor and control a Jikong Battery ☆`1,065`
- [emporia-vue-local/esphome](https://github.com/emporia-vue-local/esphome) — ESPHome to add support for the Emporia Vue 2 energy monitor ☆`824`
- [KinDR007/VictronMPPT-ESPHOME](https://github.com/KinDR007/VictronMPPT-ESPHOME) — Victron Mppt charger ve.direct to esphome node ☆`419`
- [Fabian-Schmidt/esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble) — Read Victron devices over Bluetooth ☆`419`
- [psvanstrom/esphome-p1reader](https://github.com/psvanstrom/esphome-p1reader) — ESPHome for reading P1 data from electricity meters. ☆`348`
- [syssi/esphome-pipsolar](https://github.com/syssi/esphome-pipsolar) — ESPHome component to monitor and control a pipsolar inverter ☆`162`
- [bullshit/esphome-components](https://github.com/bullshit/esphome-components) — ESPHome components for UPS monitoring and other hardware ☆`109`
- [latonita/esphome-dlms-cosem](https://github.com/latonita/esphome-dlms-cosem) — Supports DLMS/Cosem IEC IEC 62056-21 Mode E (Hdlc), session ☆`46`

<a id="esphome--environment"></a>
**Environment**

- [DomiStyle/esphome-panasonic-ac](https://github.com/DomiStyle/esphome-panasonic-ac) — Local control for Panasonic air conditioners ☆`418`
- [esphome-econet/esphome-econet](https://github.com/esphome-econet/esphome-econet) — esphome-econet is a package for controlling a Rheem ☆`383`
- [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component) — ESPHome component for AUX based air conditioners. ☆`383`
- [omerfaruk-aran/esphome_samsung_hvac_bus](https://github.com/omerfaruk-aran/esphome_samsung_hvac_bus) — Controls Samsung HVAC units over the bus ☆`330`
- [n-IA-hane/esphome-intercom](https://github.com/n-IA-hane/esphome-intercom) — VoIP Stack and ESPHome: SIP audio/video calls, dashboard ☆`311`
- [JanM321/esphome-lg-controller](https://github.com/JanM321/esphome-lg-controller) — Wired controller for LG HVAC units using ESPHome ☆`303`
- [gekkekoe/esphome-ecodan-hp](https://github.com/gekkekoe/esphome-ecodan-hp) — ESPHome Ecodan heatpump ☆`238`
- [dhewg/esphome-miot](https://github.com/dhewg/esphome-miot) — ESPHome components for MIoT devices ☆`244`
- [elupus/esphome-nibe](https://github.com/elupus/esphome-nibe) — Esphome components for nibe heat pumps ☆`129`
- [ShadowZZP/esphome-panasonic-erv](https://github.com/ShadowZZP/esphome-panasonic-erv) — Local control for Panasonic fresh-air units ☆`21`

<a id="esphome--light"></a>
**Light**

- [mmakaay/esphome-xiaomi_bslamp2](https://github.com/mmakaay/esphome-xiaomi_bslamp2) — ESPHome integration for the Xiaomi Mijia Bedside Lamp ☆`314`
- [ssieb/esphome_components](https://github.com/ssieb/esphome_components) — My collection of components for esphome ☆`253`
- [syssi/esphome-yeelight-ceiling-light](https://github.com/syssi/esphome-yeelight-ceiling-light) — ESPHome custom firmware for ESP32 based Yeelight ☆`240`
- [andyboeh/esphome-dmx512](https://github.com/andyboeh/esphome-dmx512) — ESPHOME to control DMX-512 devices via UART + RS485 module ☆`76`

<a id="esphome--network"></a>
**Network**

- [SzczepanLeon/esphome-components](https://github.com/SzczepanLeon/esphome-components) — ESPHome components for wireless M-Bus meter reading ☆`362`
- [rednblkx/HAP-ESPHome](https://github.com/rednblkx/HAP-ESPHome) — Apple HomeKit for ESPHome - Alpha WIP ☆`341`
- [nebulous/esphome-uart-link](https://github.com/nebulous/esphome-uart-link) — ESPHome UART-over-TCP components and transparent UART ☆`30`
- [tiehfood/esphome-gps-pps-ntp-server](https://github.com/tiehfood/esphome-gps-pps-ntp-server) — ESPHome GPS/PPS driven NTP server for home lab use ☆`20`

<a id="esphome--security"></a>
**Security**

- [ratgdo/esphome-ratgdo](https://github.com/ratgdo/esphome-ratgdo) — ratgdo for ESPHome ☆`568`
- [konnected-io/konnected-esphome](https://github.com/konnected-io/konnected-esphome) — ESPHome firmware configuration and recipes ☆`146`
- [uriyacovy/ESPHome_nuki_lock](https://github.com/uriyacovy/ESPHome_nuki_lock) — ESPHome lock platform for Nuki Smartlock ☆`132`
- [Dilbert66/esphome-components](https://github.com/Dilbert66/esphome-components) — Various esphome external components for auto loading ☆`26`

<a id="esphome--sensors"></a>
**Sensors**

- [francescopace/espectre](https://github.com/francescopace/espectre) — Wi-Fi motion sensing for ESP32 ☆`9,942`
- [syssi/esphome-jbd-bms](https://github.com/syssi/esphome-jbd-bms) — Monitor a JBD battery system over UART or BLE ☆`270`
## Example configurations

- [CCOSTAN/Home-AssistantConfig](https://github.com/CCOSTAN/Home-AssistantConfig) — Working configuration from Carlo Costanzo and the Bear ☆`5,340`
- [frenck/home-assistant-config](https://github.com/frenck/home-assistant-config) — My configuration, a bit different that others:) ☆`2,045`
- [arsaboo/homeassistant-config](https://github.com/arsaboo/homeassistant-config) — Personal configuration ☆`1,965`
- [basnijholt/home-assistant-config](https://github.com/basnijholt/home-assistant-config) — Personal config with documented automations ☆`1,980`
- [geekofweek/homeassistant](https://github.com/geekofweek/homeassistant) — Example Home Assistant Configs ☆`1,493`
- [DubhAd/Home-AssistantConfig](https://github.com/DubhAd/Home-AssistantConfig) — My Home Assistant configuration files ☆`691`
- [klaasnicolaas/Student-homeassistant-config](https://github.com/klaasnicolaas/Student-homeassistant-config) — Student Home configuration. ☆`222`
- [journaldethomas/home-assistant-config](https://github.com/journaldethomas/home-assistant-config) — Ma configuration Home Assistant & documentation. ☆`91`
- [KaoruKanon/homeassistant-config](https://github.com/KaoruKanon/homeassistant-config) — Ma configuration home assistant ☆`69`
## Integrations


<a id="integrations--air-quality"></a>
**Air Quality**

- [mampfes/hacs_dwd_pollenflug](https://github.com/mampfes/hacs_dwd_pollenflug) — Adds pollen forecasts from DWD to Home Assistant. ☆`150`
- [Limych/ha-iaquk](https://github.com/Limych/ha-iaquk) — Indoor Air Quality Sensor Component for Home Assistant ☆`129`
- [lichtteil/local_luftdaten](https://github.com/lichtteil/local_luftdaten) — integrates your (own) local Luftdaten sensor ☆`56`
- [amaximus/pollen_hu](https://github.com/amaximus/pollen_hu) — Home Assistant custom component for Pollen Information in Hungary ☆`17`

<a id="integrations--appliances"></a>
**Appliances**

- [mbillow/localthings](https://github.com/mbillow/localthings) — Control Samsung appliances on the local network ☆`1,527`
- [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) — Detects appliance cycles from a smart plug ☆`1,535`
- [banto6/haier](https://github.com/banto6/haier) — Haier smart home appliances ☆`1,268`
- [ekutner/home-connect-hass](https://github.com/ekutner/home-connect-hass) — Alternative (and improved) Home Connect integration ☆`1,043`
- [astrandb/miele](https://github.com/astrandb/miele) — A modern integration for Miele devices in Home Assistant ☆`260`
- [syssi/xiaomi_cooker](https://github.com/syssi/xiaomi_cooker) — Xiaomi Mi Electric Rice Cooker integration for Home Assistant ☆`158`
- [HomeAssistant-Mods/home-assistant-miele](https://github.com/HomeAssistant-Mods/home-assistant-miele) — Miele integration for Home assistant ☆`168`
- [JohNan/homeassistant-wellbeing](https://github.com/JohNan/homeassistant-wellbeing) — Get the status from your Electrolux devices connected ☆`114`
- [adamoutler/anycubic-homeassistant](https://github.com/adamoutler/anycubic-homeassistant) — Home assistant integration for Anycubic Printers. ☆`18`

<a id="integrations--battery"></a>
**Battery**

- [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) — integration to provide battery details of devices ☆`1,236`
- [jjjonesjr33/petlibro](https://github.com/jjjonesjr33/petlibro) — Petlibro | Home Assistant integration ☆`400`
- [drakhart/ha-vmoto-super-soco](https://github.com/drakhart/ha-vmoto-super-soco) — integrating your Super Soco or Vmoto Soco motorcycle ☆`18`
- [jugla/battery_consumption](https://github.com/jugla/battery_consumption) — Home Assistant Component to compute battery consumption ☆`18`

<a id="integrations--bluetooth"></a>
**Bluetooth**

- [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) — Xiaomi devices over Wi-Fi, BLE, and Zigbee ☆`6,292`
- [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) — MQTT gateway for 433MHz, IR, and BLE ☆`4,136`
- [AlexxIT/XiaomiGateway3](https://github.com/AlexxIT/XiaomiGateway3) — Local control for Xiaomi and Aqara gateways ☆`2,817`
- [custom-components/ble_monitor](https://github.com/custom-components/ble_monitor) — BLE monitor for passive BLE sensors ☆`2,257`
- [dckiller51/bodymiscale](https://github.com/dckiller51/bodymiscale) — integration that calculates body composition ☆`354`
- [gbroeckling/padspanHA](https://github.com/gbroeckling/padspanHA) — Control panel for lights, locks, and alarms ☆`310`
- [bkbilly/tpms_ble](https://github.com/bkbilly/tpms_ble) — Home Assistant custom integration for Tire Pressure sensors ☆`86`
- [hcoohb/hass-yeelightbt](https://github.com/hcoohb/hass-yeelightbt) — Home assistant custom component for Yeelight bluetooth ☆`54`
- [ruuvi-friends/ruuvi-hass.io](https://github.com/ruuvi-friends/ruuvi-hass.io) — Ruuvi tag BLE sensor for Home Assistant. ☆`42`

<a id="integrations--bridges"></a>
**Bridges**

- [arendst/Tasmota](https://github.com/arendst/Tasmota) — Alternative firmware for ESP8266 and ESP32 based devices with easy ☆`25,062`
- [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) — Zigbee to MQTT bridge, get rid of your proprietary Zigbee ☆`15,895`
- [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) — integration to manage climate systems, TVs, fans and lights ☆`2,878`
- [sidoh/esp8266_milight_hub](https://github.com/sidoh/esp8266_milight_hub) — Replacement for a Milight/LimitlessLED hub hosted ☆`1,051`
- [bieniu/ha-shellies-discovery](https://github.com/bieniu/ha-shellies-discovery) — Script that adds MQTT discovery support for Shellies ☆`331`
- [bieniu/ha-shellies-discovery-gen2](https://github.com/bieniu/ha-shellies-discovery-gen2) — Script that adds MQTT discovery support for Shellies ☆`189`
- [koying/mqtt_discoverystream_ha](https://github.com/koying/mqtt_discoverystream_ha) — Extension of HA mqtt_statestream integration ☆`19`

<a id="integrations--calendar"></a>
**Calendar**

- [franc6/ics_calendar](https://github.com/franc6/ics_calendar) — Provides an ICS (icalendar) platform for the calendar ☆`202`
- [Anrolosia/Shopping-List-with-Grocy](https://github.com/Anrolosia/Shopping-List-with-Grocy) — Shopping list integration with Grocy ☆`63`
- [rt400/Jewish-Sabbaths-Holidays](https://github.com/rt400/Jewish-Sabbaths-Holidays) — Jewish Shabbat Yomtov and Holidays times and event ☆`17`

<a id="integrations--cameras"></a>
**Cameras**

- [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) — NVR with realtime local object detection for IP cameras ☆`38,259`
- [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) — Low-latency camera streaming gateway ☆`14,817`
- [koush/scrypted](https://github.com/koush/scrypted) — Video integration and automation platform ☆`6,078`
- [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) — Real-time camera streams over WebRTC ☆`2,220`
- [JurajNyiri/HomeAssistant-Tapo-Control](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control) — Control for Tapo cameras as a component ☆`2,090`
- [valentinfrlch/ha-llmvision](https://github.com/valentinfrlch/ha-llmvision) — Visual intelligence for your home. ☆`1,543`
- [jakowenko/double-take](https://github.com/jakowenko/double-take) — UI for facial recognition training ☆`1,448`
- [fuatakgun/eufy_security](https://github.com/fuatakgun/eufy_security) — integration to manage Eufy Security devices as cameras, home ☆`1,415`
- [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) — Frigate integration for Home Assistant ☆`1,323`
- [rroller/dahua](https://github.com/rroller/dahua) — Dahua Camera and Doorbell Home Assistant Integration ☆`583`
- [twrecked/hass-aarlo](https://github.com/twrecked/hass-aarlo) — Unofficial Arlo integration. Connect cameras, doorbells, lights ☆`488`
- [roleoroleo/yi-hack_ha_integration](https://github.com/roleoroleo/yi-hack_ha_integration) — Yi camera custom firmware integration ☆`284`
- [maciej-or/hikvision_next](https://github.com/maciej-or/hikvision_next) — Home Assistant integration for Hikvision NVRs and IP cameras ☆`229`
- [elad-bar/ha-blueiris](https://github.com/elad-bar/ha-blueiris) — Integration with Blue Iris Video Security Software ☆`196`
- [felipecrs/hass-expose-camera-stream-source](https://github.com/felipecrs/hass-expose-camera-stream-source) — Allows to import cameras into go2rtc ☆`161`
- [tomasbedrich/home-assistant-hikconnect](https://github.com/tomasbedrich/home-assistant-hikconnect) — integration to communicate with Hikvision smart ☆`78`
- [TheRealWaldo/thermal](https://github.com/TheRealWaldo/thermal) — Thermal Vision Sensor and Camera for Home Assistant ☆`77`
- [DeerMaximum/QR-Code-Generator](https://github.com/DeerMaximum/QR-Code-Generator) — Camera that shows a QR code ☆`62`
- [elad-bar/ha-shinobi](https://github.com/elad-bar/ha-shinobi) — Shinobi Video custom component for HA ☆`54`
- [Limych/ha-beward](https://github.com/Limych/ha-beward) — Beward security Cameras and Doorbells ☆`26`

<a id="integrations--cars--ev"></a>
**Cars & EV**

- [Hyundai-Kia-Connect/kia_uvo](https://github.com/Hyundai-Kia-Connect/kia_uvo) — HACS integration that supports Kia Connect(Uvo) ☆`1,006`
- [alandtse/tesla](https://github.com/alandtse/tesla) — Tesla. This requires a refresh token be generated by third-party apps ☆`793`
- [robinostlund/homeassistant-volkswagencarnet](https://github.com/robinostlund/homeassistant-volkswagencarnet) — Volkswagen Carnet Component ☆`721`
- [marq24/ha-fordpass](https://github.com/marq24/ha-fordpass) — Ford and Lincoln vehicles, including EVs ☆`701`
- [lbbrhzn/ocpp](https://github.com/lbbrhzn/ocpp) — integration for electric vehicle chargers that support the Open Charge ☆`417`
- [jonasbkarlsson/ev_smart_charging](https://github.com/jonasbkarlsson/ev_smart_charging) — Electric vehicle smart charging for Home Assistant. ☆`335`
- [nordicopen/easee_hass](https://github.com/nordicopen/easee_hass) — Easee EV charger integration ☆`288`
- [pypolestar/polestar_api](https://github.com/pypolestar/polestar_api) — Polestar API - Home Assistant Component ☆`287`
- [syssi/homeassistant-goecharger-mqtt](https://github.com/syssi/homeassistant-goecharger-mqtt) — go-eCharger integration using the MQTT API ☆`132`
- [gndean/home-assistant-hypervolt-charger](https://github.com/gndean/home-assistant-hypervolt-charger) — integration for Hypervolt EV charger ☆`103`
- [mbillow/ha-chargepoint](https://github.com/mbillow/ha-chargepoint) — Home Assistant ChargePoint EV Charger Integration ☆`89`
- [jesserockz/ha-leafspy](https://github.com/jesserockz/ha-leafspy) — integration to receive live data sent from the LeafSpy app ☆`37`
- [mandarons/ha-bouncie](https://github.com/mandarons/ha-bouncie) — Bouncie.com - track your car stuff ☆`50`
- [sockless-coding/garo_wallbox](https://github.com/sockless-coding/garo_wallbox) — Garo wallbox - Home Assistant Component ☆`26`

<a id="integrations--climate"></a>
**Climate**

- [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) — local handling for Tuya devices ☆`4,044`
- [wuwentao/midea_ac_lan](https://github.com/wuwentao/midea_ac_lan) — Auto-configure and then control your Midea M-Smart devices ☆`1,968`
- [KartoffelToby/better_thermostat](https://github.com/KartoffelToby/better_thermostat) — Extra features for thermostatic radiator valves ☆`1,609`
- [jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat) — full featured Thermostat: presets, window, motion ☆`1,321`
- [snazzybean/roommind](https://github.com/snazzybean/roommind) — Room climate control that learns the room ☆`668`
- [hass-gree/gree-climate](https://github.com/hass-gree/gree-climate) — Custom Gree climate component written in Python3 ☆`540`
- [ScratMan/HASmartThermostat](https://github.com/ScratMan/HASmartThermostat) — Smart Thermostat with PID controller for HomeAssistant ☆`550`
- [jseidl/magic-areas](https://github.com/jseidl/magic-areas) — Smart areas with batteries included for Home Assistant ☆`534`
- [syssi/xiaomi_fan](https://github.com/syssi/xiaomi_fan) — Xiaomi Mi Smart Fan integration for Home Assistant ☆`510`
- [syssi/xiaomi_airpurifier](https://github.com/syssi/xiaomi_airpurifier) — Xiaomi Mi Air Purifier and Xiaomi Mi Air Humidifier ☆`502`
- [nbogojevic/homeassistant-midea-air-appliances-lan](https://github.com/nbogojevic/homeassistant-midea-air-appliances-lan) — adding support for controlling Midea ☆`493`
- [libdyson-wg/ha-dyson](https://github.com/libdyson-wg/ha-dyson) — Wi-Fi connected Dyson devices ☆`452`
- [syssi/xiaomi_airconditioningcompanion](https://github.com/syssi/xiaomi_airconditioningcompanion) — Xiaomi Mi and Aqara Air Conditioning Companion ☆`410`
- [audiconnect/audi_connect_ha](https://github.com/audiconnect/audi_connect_ha) — Adds an audi connect integration to home assistant ☆`387`
- [signalkraft/mypyllant-component](https://github.com/signalkraft/mypyllant-component) — component for the myVAILLANT API, controls Vaillant ☆`358`
- [bosch-thermostat/home-assistant-bosch-custom-component](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component) — HA for Bosch thermostats ☆`330`
- [asantaga/wiserHomeAssistantPlatform](https://github.com/asantaga/wiserHomeAssistantPlatform) — Platform and related climate/sensors to support ☆`336`
- [andreadegiovine/homeassistant-stellantis-vehicles](https://github.com/andreadegiovine/homeassistant-stellantis-vehicles) — Integrate Stellantis vehicles ☆`314`
- [sockless-coding/panasonic_cc](https://github.com/sockless-coding/panasonic_cc) — Panasonic Comfort Cloud - Home Assistant Component ☆`282`
- [Alexwijn/SAT](https://github.com/Alexwijn/SAT) — Smart Autotune Thermostat (SAT) works with many compatible gateways ☆`270`
- [scottyphillips/echonetlite_homeassistant](https://github.com/scottyphillips/echonetlite_homeassistant) — use with ECHONET enabled devices. ☆`262`
- [swingerman/ha-dual-smart-thermostat](https://github.com/swingerman/ha-dual-smart-thermostat) — Thermostat with separate heat and cool setpoints ☆`241`
- [iprak/winix](https://github.com/iprak/winix) — integration for Winix air purifiers, dehumidifiers, and air conditioners ☆`212`
- [osk2/panasonic_smart_app](https://github.com/osk2/panasonic_smart_app) — Panasonic Smart App integration for Home Assistant. ☆`140`
- [dahlb/ha_carrier](https://github.com/dahlb/ha_carrier) — Carrier Infinity Integration for Home Assistant ☆`118`
- [iprak/sensi](https://github.com/iprak/sensi) — HomeAssistant integration for Sensi thermostat ☆`115`
- [barban-dev/homeassistant-midea-dehumidifier](https://github.com/barban-dev/homeassistant-midea-dehumidifier) — EVA II PRO WiFi Smart Dehumidifier ☆`112`
- [kamaradclimber/heishamon-homeassistant](https://github.com/kamaradclimber/heishamon-homeassistant) — integration for heatpumps handled by heishamon ☆`106`
- [Limych/ha-apparent-temperature](https://github.com/Limych/ha-apparent-temperature) — Sensor of Apparent Temperature for Home Assistant. ☆`126`
- [custom-components/climate.programmable_thermostat](https://github.com/custom-components/climate.programmable_thermostat) — Programmable thermostat that let you ☆`117`
- [golles/ha-kamstrup_403](https://github.com/golles/ha-kamstrup_403) — integrates the Kamstrup 403 heating system ☆`92`
- [Corsw/homeassistant-generic-hygrostat](https://github.com/Corsw/homeassistant-generic-hygrostat) — humidity-rise based ventilation control ☆`98`
- [stackia/ha-deye-dehumidifier](https://github.com/stackia/ha-deye-dehumidifier) — Control Deye Dehumidifier devices ☆`84`
- [dominikamann/oekofen-pellematic-compact](https://github.com/dominikamann/oekofen-pellematic-compact) — Community integration for koFEN pellet heaters ☆`74`
- [danielrivard/homeassistant-innova](https://github.com/danielrivard/homeassistant-innova) — Integration for Innova 2.0 Heat Pump and AirLeaf ☆`57`
- [denpamusic/homeassistant-plum-ecomax](https://github.com/denpamusic/homeassistant-plum-ecomax) — Plum ecoMAX boiler controller integration. ☆`54`
- [cyberjunky/home-assistant-toon_climate](https://github.com/cyberjunky/home-assistant-toon_climate) — provides a climate device for rooted Toon ☆`53`
- [algirdasc/hass-floureon](https://github.com/algirdasc/hass-floureon) — Floureon (Broadlink based) thermostat integration ☆`50`
- [kpoppel/homeassistant-eforsyning](https://github.com/kpoppel/homeassistant-eforsyning) — module enabling retrieval of regional heating data ☆`50`
- [cyr-ius/hass-heatzy](https://github.com/cyr-ius/hass-heatzy) — Climate Home Assistant component for Heatzy Pilot ☆`48`
- [atxbyea/samsungrac](https://github.com/atxbyea/samsungrac) — Home Assistant Climate Device for controlling (not only) Samsung AC ☆`69`
- [ha-warmup/warmup](https://github.com/ha-warmup/warmup) — integration for Warmup heating thermostats as a HACS integration ☆`44`
- [cyberjunky/home-assistant-toon_smartmeter](https://github.com/cyberjunky/home-assistant-toon_smartmeter) — reads and displays sensor values ☆`39`
- [aceindy/Duepi_EVO](https://github.com/aceindy/Duepi_EVO) — Control Duepi_evo based pellet stoves over wifi using ESPLink ☆`40`
- [klejejs/ha-thermia-heat-pump-integration](https://github.com/klejejs/ha-thermia-heat-pump-integration) — Thermia Heat Pump Integration ☆`57`
- [joggs/home_assistant_ebeco](https://github.com/joggs/home_assistant_ebeco) — Integration for Ebeco thermostats ☆`37`
- [djerik/wavinsentio-ha](https://github.com/djerik/wavinsentio-ha) — component for monitoring and administration of Wavin Sentio ☆`38`
- [nyffchanium/argoclima-integration](https://github.com/nyffchanium/argoclima-integration) — integration for Argoclima (Argo) climate control ☆`32`
- [ThermIQ/thermiq_mqtt-ha](https://github.com/ThermIQ/thermiq_mqtt-ha) — integration of ThermIQ-MQTT, providing control and logging ☆`30`
- [yonatanp/electrasmart-custom-component](https://github.com/yonatanp/electrasmart-custom-component) — Home automation integration with Electra Smart ☆`32`
- [sanghviharshit/ha-mila](https://github.com/sanghviharshit/ha-mila) — Mila Air Purifier (Unofficial) ☆`50`
- [mbuchber/ha_heliotherm](https://github.com/mbuchber/ha_heliotherm) — Home Assistant Custom Component for Heliotherm Heatpumps ☆`29`
- [JurajNyiri/HomeAssistant-Atrea](https://github.com/JurajNyiri/HomeAssistant-Atrea) — allowing control of Atrea ventilation units ☆`28`
- [nickneos/HA_harmony_climate_component](https://github.com/nickneos/HA_harmony_climate_component) — Use a Harmony Hub to control an IR controlled ☆`30`
- [hmn/siku-integration](https://github.com/hmn/siku-integration) — Siku Fan Integration (Siku / Duka / Oxxify / Blauberg) ☆`25`
- [robbinjanssen/home-assistant-ojmicroline-thermostat](https://github.com/robbinjanssen/home-assistant-ojmicroline-thermostat) — OJ Microline Wi-Fi thermostat ☆`19`
- [dgomes/ha_generic_water_heater](https://github.com/dgomes/ha_generic_water_heater) — Home Assistant Custom Component - Generic Water Heater ☆`16`
- [rsnodgrass/hass-lunos](https://github.com/rsnodgrass/hass-lunos) — LUNOS HRV Ventilation Fan Control for Home Assistant ☆`31`
- [Anonym-tsk/homeassistant-climate-xiaomi-remote](https://github.com/Anonym-tsk/homeassistant-climate-xiaomi-remote) — Xiaomi IR Climate Component ☆`32`

<a id="integrations--covers"></a>
**Covers**

- [albertogeniola/meross-homeassistant](https://github.com/albertogeniola/meross-homeassistant) — leverages the Meross IoT library to integrate ☆`864`

<a id="integrations--energy"></a>
**Energy**

- [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) — calculate estimated power consumption of lights ☆`1,671`
- [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) — The power of energy measurements in your house ☆`1,284`
- [thomluther/ha-anker-solix](https://github.com/thomluther/ha-anker-solix) — Home Assistant integration for Anker Solix Power devices ☆`1,146`
- [BottlecapDave/HomeAssistant-OctopusEnergy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy) — Unofficial Octopus Energy integration ☆`1,060`
- [petretiandrea/home-assistant-tapo-p100](https://github.com/petretiandrea/home-assistant-tapo-p100) — control Tapo devices. ☆`990`
- [wlcrs/huawei_solar](https://github.com/wlcrs/huawei_solar) — Home Assistant integration for Huawei Solar inverters via Modbus ☆`957`
- [marq24/ha-evcc](https://github.com/marq24/ha-evcc) — integration for evcc- optimized charging of electric vehicles ☆`941`
- [magico13/ha-emporia-vue](https://github.com/magico13/ha-emporia-vue) — Home Assistant Integration for Emporia Vue Energy Monitor ☆`769`
- [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman) — Solarman Stick Logger integration for Home Assistant ☆`563`
- [custom-components/nordpool](https://github.com/custom-components/nordpool) — allows you to pull in the energy prices ☆`581`
- [wills106/homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus) — SolaX Power Modbus custom_component ☆`538`
- [BJReplay/ha-solcast-solar](https://github.com/BJReplay/ha-solcast-solar) — Solcast Integration for Home Assistant ☆`485`
- [rabits/ha-ef-ble](https://github.com/rabits/ha-ef-ble) — Unofficial EcoFlow BLE Home Assistant integration ☆`452`
- [binsentsu/home-assistant-solaredge-modbus](https://github.com/binsentsu/home-assistant-solaredge-modbus) — Component for reading data locally ☆`422`
- [patman15/BMS_BLE-HA](https://github.com/patman15/BMS_BLE-HA) — allows to monitor Bluetooth Low Energy (BLE) battery management ☆`383`
- [nathanmarlor/foxess_modbus](https://github.com/nathanmarlor/foxess_modbus) — FoxESS inverter integration ☆`355`
- [suaveolent/ha-hoymiles-wifi](https://github.com/suaveolent/ha-hoymiles-wifi) — Hoymiles inverters over Wi-Fi ☆`364`
- [uvejota/homeassistant-edata](https://github.com/uvejota/homeassistant-edata) — integration for spanish energy data providers ☆`342`
- [WillCodeForCats/solaredge-modbus-multi](https://github.com/WillCodeForCats/solaredge-modbus-multi) — Complete SolarEdge Integration (Modbus/TCP) ☆`344`
- [hultenvp/solis-sensor](https://github.com/hultenvp/solis-sensor) — integration for the SolisCloud PV Monitoring portal ☆`335`
- [sfstar/hass-victron](https://github.com/sfstar/hass-victron) — Integration to fetch data from the victron gx device via modbusTCP ☆`323`
- [mampfes/ha_epex_spot](https://github.com/mampfes/ha_epex_spot) — Adds EPEX Spot data to Home Assistant. ☆`326`
- [MTrab/energidataservice](https://github.com/MTrab/energidataservice) — Fetches spot prices from Energi Data Service ☆`287`
- [JaccoR/hass-entso-e](https://github.com/JaccoR/hass-entso-e) — Integration to fetch day ahead energy prices from European ☆`281`
- [jmcollin78/solar_optimizer](https://github.com/jmcollin78/solar_optimizer) — Solar Optimizer integration starts and stops ☆`250`
- [tijsverkoyen/HomeAssistant-FusionSolar](https://github.com/tijsverkoyen/HomeAssistant-FusionSolar) — Integrate FusionSolar into your Home Assistant. ☆`244`
- [mletenay/home-assistant-goodwe-inverter](https://github.com/mletenay/home-assistant-goodwe-inverter) — Experimental version of integration for Goodwe ☆`247`
- [macxq/foxess-ha](https://github.com/macxq/foxess-ha) — & FoxESS integration. Monitor you photovoltaic installation directly ☆`228`
- [DarwinsBuddy/WienerNetzeSmartmeter](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter) — WienerNetze smart meter sensors ☆`230`
- [hif2k1/battery_sim](https://github.com/hif2k1/battery_sim) — home battery simulator - allows you to model how much energy you ☆`231`
- [PiotrMachowski/Home-Assistant-custom-components-Tauron-AMIplus](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Tauron-AMIplus) — uses unofficial API ☆`233`
- [martinarva/dynamic_energy_cost](https://github.com/martinarva/dynamic_energy_cost) — integration to provide real-time and cumulative energy ☆`209`
- [toreamun/amshan-homeassistant](https://github.com/toreamun/amshan-homeassistant) — Power meter integration for AMS, HAN, and P1 ☆`179`
- [saniho/apiEnedis](https://github.com/saniho/apiEnedis) — a custom_component to get Enedis data consumption ☆`175`
- [TimSoethout/goodwe-sems-home-assistant](https://github.com/TimSoethout/goodwe-sems-home-assistant) — integration for monitoring GoodWe SEMS+ solar ☆`147`
- [weltenwort/home-assistant-rct-power-integration](https://github.com/weltenwort/home-assistant-rct-power-integration) — integrate with RCT Power inverters. ☆`112`
- [CJNE/ha-sunspec](https://github.com/CJNE/ha-sunspec) — Home Assistant customcomponent for SunSpec modbus devices ☆`89`
- [luuuis/hass_omie](https://github.com/luuuis/hass_omie) — OMIE Home Assistant Integration ☆`82`
- [cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant](https://github.com/cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant) — Calculate Taipower ☆`81`
- [robbinjanssen/home-assistant-omnik-inverter](https://github.com/robbinjanssen/home-assistant-omnik-inverter) — Read the current, daily and total Wh ☆`70`
- [Aohzan/hass-prixcarburant](https://github.com/Aohzan/hass-prixcarburant) — Fuel prices at stations in France ☆`57`
- [jrfernandes/ontario_energy_board](https://github.com/jrfernandes/ontario_energy_board) — component that installs a sensor with the current ☆`78`
- [miguelangellv/ha-gas-station-spain](https://github.com/miguelangellv/ha-gas-station-spain) — Home Assistant Component for Gas Stations of Spain ☆`62`
- [miguelangellv/ha-octopus-spain](https://github.com/miguelangellv/ha-octopus-spain) — Componente para que obtiene la ultima factura y la Solar ☆`59`
- [pawelhulek/pgnig-sensor](https://github.com/pawelhulek/pgnig-sensor) — This sensor is gathering gas usage data from PGNIG ebok page. ☆`58`
- [linsvensson/sensor.greenely](https://github.com/linsvensson/sensor.greenely) — get usage data and prices from Greenely ☆`56`
- [wimb0/home-assistant-saj-r5-modbus](https://github.com/wimb0/home-assistant-saj-r5-modbus) — Component for reading data locally from SAJ R5 ☆`57`
- [elden1337/hass-peaq](https://github.com/elden1337/hass-peaq) — aids in both peak-level energy charge avoidance and spotprice-aware ☆`70`
- [henricm/ha-ferroamp](https://github.com/henricm/ha-ferroamp) — Ferroamp MQTT sensors for EnergyHub, SSO, ESM and ESO ☆`41`
- [knudsvik/EnergyScore](https://github.com/knudsvik/EnergyScore) — score how energy is utilized based on price point ☆`40`
- [azogue/ha-pvpc-custom](https://github.com/azogue/ha-pvpc-custom) — Spain electricity hourly pricing (PVPC) ☆`36`
- [epaulsen/energytariff](https://github.com/epaulsen/energytariff) — HACS Integration for monitoring Norwegian grid tariff level ☆`36`
- [luuuis/hass_wibeee](https://github.com/luuuis/hass_wibeee) — Home Assistant: Wibeee energy monitor custom component ☆`32`
- [Breina/PowerTagGateway](https://github.com/Breina/PowerTagGateway) — integration for EcoStruxure gateways; SmartLink, PowerTag Link ☆`29`
- [LavermanJJ/home-assistant-solarfocus](https://github.com/LavermanJJ/home-assistant-solarfocus) — Solarfocus eco manager touch integration ☆`29`
- [alexdelprete/ha-abb-powerone-pvi-sunspec](https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec) — ABB, Power-One, and FIMER SunSpec inverters ☆`28`
- [myTselection/Carbu_com](https://github.com/myTselection/Carbu_com) — Actual fuel prices (super, diesel, lpg) per gasstation supported ☆`40`
- [djansen1987/SAJeSolar](https://github.com/djansen1987/SAJeSolar) — SAJ eSolar Portal Sensors ☆`42`
- [drc38/Fronius_solarweb](https://github.com/drc38/Fronius_solarweb) — Home Assistant integration for cloud-based Fronius Solar.web api ☆`17`
- [mmillmor/geo_home](https://github.com/mmillmor/geo_home) — Geo Home smart meter integration for Home Assistant ☆`34`
- [jugla/keyatome](https://github.com/jugla/keyatome) — component to handle key atome (linky) -conso live feature ☆`32`
- [jnxxx/homeassistant-dabblerdk_powermeterreader](https://github.com/jnxxx/homeassistant-dabblerdk_powermeterreader) — Reads Echelon meters via the Dabbler ☆`19`
- [J-Lindvig/Fuelprices_DK](https://github.com/J-Lindvig/Fuelprices_DK) — Scraping of 5 types of fuel from 8 different fuelcompanies ☆`21`
- [slesinger/HomeAssistant-PREdistribuce](https://github.com/slesinger/HomeAssistant-PREdistribuce) — integration to display info about energy plan ☆`17`

<a id="integrations--finance"></a>
**Finance**

- [Chouffy/home_assistant_tgtg](https://github.com/Chouffy/home_assistant_tgtg) — TooGoodToGo items stock as sensor in Home Assistant ☆`101`
- [iprak/yahoofinance](https://github.com/iprak/yahoofinance) — component which allows you to get stock updates from Yahoo finance. ☆`123`
- [custom-components/sensor.avanza_stock](https://github.com/custom-components/sensor.avanza_stock) — get stock data from Avanza ☆`71`

<a id="integrations--health"></a>
**Health**

- [prestomation/resmed_myair_sensors](https://github.com/prestomation/resmed_myair_sensors) — Daily CPAP data from ResMed myAir ☆`208`
- [IATkachenko/HA-SleepAsAndroid](https://github.com/IATkachenko/HA-SleepAsAndroid) — Sleep As Android integration for Home Assistant ☆`192`
- [yo-han/Home-Assistant-Carelink](https://github.com/yo-han/Home-Assistant-Carelink) — Unofficial Home Assistant Carelink Component ☆`43`

<a id="integrations--lighting"></a>
**Lighting**

- [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) — Adaptive Lighting custom component for Home Assistant ☆`3,615`
- [wessamlauf/homeassistant-frosted-glass-themes](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) — Beautiful and modern Theme ☆`1,086`
- [claytonjn/hass-circadian_lighting](https://github.com/claytonjn/hass-circadian_lighting) — Circadian Lighting ☆`909`
- [krahabb/meross_lan](https://github.com/krahabb/meross_lan) — Home Assistant integration for Meross devices ☆`783`
- [LaggAt/hacs-govee](https://github.com/LaggAt/hacs-govee) — A HACS repository for Govee light integration ☆`368`
- [danobot/entity-controller](https://github.com/danobot/entity-controller) — Entity and lighting controller for managing devices ☆`319`
- [dave-code-ruiz/elkbledom](https://github.com/dave-code-ruiz/elkbledom) — LED STRIP NAMED ELK-, MELK-, LEDBLE or XROCKER ☆`227`
- [mvdwetering/huesyncbox](https://github.com/mvdwetering/huesyncbox) — control the Philips Hue Play Sync devices ☆`165`
- [monty68/uniled](https://github.com/monty68/uniled) — Universal Light Controller Integration for Home Assistant ☆`144`
- [ZacheryThomas/homeassistant-smartrent](https://github.com/ZacheryThomas/homeassistant-smartrent) — SmartRent Locks, Thermostats, Sensors ☆`133`
- [fsaris/home-assistant-awox](https://github.com/fsaris/home-assistant-awox) — AwoX mesh light integration for Home Assistant ☆`94`
- [syssi/philipslight](https://github.com/syssi/philipslight) — Xiaomi Philips Lights integration for Home Assistant ☆`74`
- [bdunn44/hass-jellyfish-lighting](https://github.com/bdunn44/hass-jellyfish-lighting) — A Jellyfish Lighting integration for Home Assistant ☆`21`
- [tomasbedrich/home-assistant-skydance](https://github.com/tomasbedrich/home-assistant-skydance) — integration for communication with Skydance ☆`16`
- [MrSleeps/Juwel-HeliaLux-Home-Assistant-Custom-Component](https://github.com/MrSleeps/Juwel-HeliaLux-Home-Assistant-Custom-Component) — control and monitor your Juwel ☆`19`

<a id="integrations--logging"></a>
**Logging**

- [ualex73/monitor_docker](https://github.com/ualex73/monitor_docker) — Monitor Docker containers from Home Assistant ☆`418`
- [tomaae/homeassistant-truenas](https://github.com/tomaae/homeassistant-truenas) — TrueNAS integration for Home Assistant ☆`389`
- [tinkerologie/ha-unraid](https://github.com/tinkerologie/ha-unraid) — Monitor and control your Unraid server directly ☆`264`
- [legrego/homeassistant-elasticsearch](https://github.com/legrego/homeassistant-elasticsearch) — Publish Home-Assistant events to Elasticsearch ☆`163`

<a id="integrations--mail"></a>
**Mail**

- [moralmunky/Home-Assistant-Mail-And-Packages](https://github.com/moralmunky/Home-Assistant-Mail-And-Packages) — integration providing day of package ☆`905`
- [BobTheShoplifter/HomeAssistant-Posten](https://github.com/BobTheShoplifter/HomeAssistant-Posten) — Posten integrasjon som trigger dagen nar posten ☆`43`

<a id="integrations--media"></a>
**Media**

- [music-assistant/server](https://github.com/music-assistant/server) — Library manager for music and speakers ☆`3,429`
- [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) — allow control of Amazon Alexa devices ☆`2,018`
- [AlexxIT/YandexStation](https://github.com/AlexxIT/YandexStation) — Control Yandex Station and other Alice devices ☆`2,037`
- [thomasloven/hass-browser_mod](https://github.com/thomasloven/hass-browser_mod) — integration to turn your browser into a controllable ☆`1,863`
- [dext0r/yandex_smart_home](https://github.com/dext0r/yandex_smart_home) — Control devices through Alice or Marusia ☆`1,106`
- [fondberg/spotcast](https://github.com/fondberg/spotcast) — start Spotify playback on an idle chromecast device as well ☆`814`
- [ollo69/ha-samsungtv-smart](https://github.com/ollo69/ha-samsungtv-smart) — SamsungTV Smart integration with SmartThings API Support. ☆`689`
- [leikoilja/ha-google-home](https://github.com/leikoilja/ha-google-home) — Google Home and Nest speakers: alarms, timers and Bluetooth ☆`581`
- [b0mbays/continuously_casting_dashboards](https://github.com/b0mbays/continuously_casting_dashboards) — Casts a dashboard to a Chromecast ☆`532`
- [Sennevds/media_player.template](https://github.com/Sennevds/media_player.template) — Template media_player for Home Assistant ☆`152`
- [parautenbach/hass-shairport-sync](https://github.com/parautenbach/hass-shairport-sync) — custom media player that allows you to control ☆`123`
- [mvdwetering/yamaha_ynca](https://github.com/mvdwetering/yamaha_ynca) — support Yamaha AV receivers with the YNCA protocol ☆`117`
- [jjlawren/sonos_cloud](https://github.com/jjlawren/sonos_cloud) — Sonos cloud API integration with improved TTS/alerts handling ☆`142`
- [RogerSelwyn/Home_Assistant_SkyQ_MediaPlayer](https://github.com/RogerSelwyn/Home_Assistant_SkyQ_MediaPlayer) — Home Assistant SkyQ Media player component ☆`112`
- [dylandoamaral/trakt-integration](https://github.com/dylandoamaral/trakt-integration) — Trakt integration compatible with upcoming media card ☆`62`
- [wizmo2/zidoo-player](https://github.com/wizmo2/zidoo-player) — Home-assistant and api wrapper for Zidoo Media Players ☆`44`
- [giachello/mlgw](https://github.com/giachello/mlgw) — components integrates Bang & Olufsen Master Link Gateway and Beolink ☆`35`
- [giachello/beoplay](https://github.com/giachello/beoplay) — component to control BeoPlay including TVs, Speakers and others. ☆`32`
- [N0ciple/hass-kef-connector](https://github.com/N0ciple/hass-kef-connector) — A Home Assistant integration for KEF speakers ☆`31`
- [AkA57/liveboxtvuhd](https://github.com/AkA57/liveboxtvuhd) — Livebox TV UHD custom component for Home Assistant ☆`44`
- [B5r1oJ0A9G/teufel_raumfeld](https://github.com/B5r1oJ0A9G/teufel_raumfeld) — Integration for Teufel smart speaker ☆`43`
- [jtbgroup/kodi-media-sensors](https://github.com/jtbgroup/kodi-media-sensors) — feed multiple sensors in Home Assistan and so custom cards ☆`18`
- [sprocket-9/hacs-nuvo-serial](https://github.com/sprocket-9/hacs-nuvo-serial) — control a Nuvo Grand Concerto/Essentia G multi-zone ☆`17`
- [bertbert72/HomeAssistant_VirginTivo](https://github.com/bertbert72/HomeAssistant_VirginTivo) — component for control of Virgin Media Tivo boxes ☆`29`

<a id="integrations--network"></a>
**Network**

- [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) — Links multiple home-assistant instances ☆`1,297`
- [christiaangoossens/hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth) — OpenID Connect authentication provider ☆`1,199`
- [bastgau/ha-pi-hole-v6](https://github.com/bastgau/ha-pi-hole-v6) — Pi-hole integration with extra controls ☆`527`
- [tomaae/homeassistant-mikrotik_router](https://github.com/tomaae/homeassistant-mikrotik_router) — Mikrotik router integration for Home Assistant ☆`480`
- [AlexandrErohin/home-assistant-tplink-router](https://github.com/AlexandrErohin/home-assistant-tplink-router) — TP-Link and Mercusys router administration ☆`417`
- [Vaskivskyi/ha-asusrouter](https://github.com/Vaskivskyi/ha-asusrouter) — Monitor and control your AsusWRT-powered router ☆`265`
- [travisghansen/hass-pfsense](https://github.com/travisghansen/hass-pfsense) — pfSense integration with Home Assistant ☆`248`
- [cavefire/hass-openid](https://github.com/cavefire/hass-openid) — OIDC integration for Home Assistant ☆`219`
- [elad-bar/ha-edgeos](https://github.com/elad-bar/ha-edgeos) — Integration with EdgeOS (Ubiquiti) ☆`147`
- [cyr-ius/hass-livebox-component](https://github.com/cyr-ius/hass-livebox-component) — Livebox Component for Home assistant ☆`98`
- [dscao/ikuai](https://github.com/dscao/ikuai) — Home Assistant integration for iKuai Router ☆`95`
- [vmakeev/huawei_mesh_router](https://github.com/vmakeev/huawei_mesh_router) — Huawei mesh router component for Home Assistant ☆`82`

<a id="integrations--other"></a>
**Other**

- [XiaoMi/ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home) — Xiaomi Home Integration for Home Assistant ☆`22,408`
- [hacs/integration](https://github.com/hacs/integration) — HACS gives you a powerful UI to handle downloads of all your custom ☆`7,901`
- [make-all/tuya-local](https://github.com/make-all/tuya-local) — Local support for Tuya devices in Home Assistant ☆`3,827`
- [AlexxIT/SonoffLAN](https://github.com/AlexxIT/SonoffLAN) — Control Sonoff Devices with eWeLink (original) firmware over LAN ☆`3,366`
- [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) — A Home Assistant Integration for Bambu Lab Printers ☆`2,505`
- [frenck/spook](https://github.com/frenck/spook) — A scary powerful toolbox for Home Assistant ☆`2,019`
- [ollo69/ha-smartthinq-sensors](https://github.com/ollo69/ha-smartthinq-sensors) — SmartThinQ LG devices ☆`1,335`
- [SecKatie/ha-wyzeapi](https://github.com/SecKatie/ha-wyzeapi) — Home Assistant Integration for Wyze devices. ☆`1,019`
- [dougiteixeira/proxmoxve](https://github.com/dougiteixeira/proxmoxve) — Proxmox VE Custom Integration Home Assistant ☆`1,004`
- [tolwi/hassio-ecoflow-cloud](https://github.com/tolwi/hassio-ecoflow-cloud) — EcoFlow Cloud Integration for Home Assistant ☆`936`
- [dolezsa/thermal_comfort](https://github.com/dolezsa/thermal_comfort) — Thermal Comfort sensor for HA ☆`941`
- [Olen/homeassistant-plant](https://github.com/Olen/homeassistant-plant) — Alternative Plant component of home assistant ☆`893`
- [niceboygithub/AqaraGateway](https://github.com/niceboygithub/AqaraGateway) — Aqara Gateway/Hub integration for Home Assistant ☆`651`
- [StyraHem/ShellyForHASS](https://github.com/StyraHem/ShellyForHASS) — Shelly smart home platform for Home Assistant ☆`633`
- [SukramJ/homematicip_local](https://github.com/SukramJ/homematicip_local) — custom component for HomeMatic(IP) that connects to OpenCCU ☆`617`
- [cyberjunky/home-assistant-garmin_connect](https://github.com/cyberjunky/home-assistant-garmin_connect) — Garmin Connect integration allows you ☆`596`
- [Sian-Lee-SA/Home-Assistant-Switch-Manager](https://github.com/Sian-Lee-SA/Home-Assistant-Switch-Manager) — Handles wireless switch button presses ☆`588`
- [Olen/home-assistant-openplantbook](https://github.com/Olen/home-assistant-openplantbook) — Integration to search and fetch data ☆`580`
- [chris-mc1/homeconnect_local_hass](https://github.com/chris-mc1/homeconnect_local_hass) — Home Connect integration using direct communication ☆`551`
- [marcolivierarsenault/moonraker-home-assistant](https://github.com/marcolivierarsenault/moonraker-home-assistant) — integration for Moonraker, Klipper ☆`516`
- [hasscc/hass-edge-tts](https://github.com/hasscc/hass-edge-tts) — Microsoft Edge TTS for Home Assistant, no need for app_key ☆`491`
- [danieldotnl/ha-multiscrape](https://github.com/danieldotnl/ha-multiscrape) — Scrape several values from one HTTP response ☆`458`
- [KoljaWindeler/ytube_music_player](https://github.com/KoljaWindeler/ytube_music_player) — YouTube music player for homeassistant ☆`402`
- [vasqued2/ha-teamtracker](https://github.com/vasqued2/ha-teamtracker) — integration that provides real-time scores ☆`397`
- [Limych/ha-average](https://github.com/Limych/ha-average) — Average Sensor for Home Assistant ☆`414`
- [kongo09/philips-airpurifier-coap](https://github.com/kongo09/philips-airpurifier-coap) — Philips AirPurifier. Supports local CoAP protocol. ☆`394`
- [itchannel/fordpass-ha](https://github.com/itchannel/fordpass-ha) — Fordpass integration for Home Assistant ☆`390`
- [ReneNulschDE/mbapi2020](https://github.com/ReneNulschDE/mbapi2020) — integrate Mercedes-Benz cars into Home-Assistant ☆`366`
- [mrk-its/homeassistant-blitzortung](https://github.com/mrk-its/homeassistant-blitzortung) — fetching lightning data from blitzortung.org ☆`362`
- [RobertD502/home-assistant-petkit](https://github.com/RobertD502/home-assistant-petkit) — Home Assistant integration for PetKit devices ☆`359`
- [MTrab/landroid_cloud](https://github.com/MTrab/landroid_cloud) — Landroid Cloud component for Home Assistant ☆`351`
- [sebr/bhyve-home-assistant](https://github.com/sebr/bhyve-home-assistant) — Orbit BHyve custom component for Home Assistant ☆`338`
- [py-smart-gardena/hass-gardena-smart-system](https://github.com/py-smart-gardena/hass-gardena-smart-system) — integration for Gardena Smart System ☆`322`
- [amosyuen/ha-tplink-deco](https://github.com/amosyuen/ha-tplink-deco) — Home Assistant TP-Link Deco Custom Component ☆`311`
- [mdeweerd/zha-toolkit](https://github.com/mdeweerd/zha-toolkit) — Zigbee Toolkit - service for "rare" Zigbee operations using ZHA ☆`314`
- [gvigroux/hon](https://github.com/gvigroux/hon) — Haier, Candy, and Hoover appliances ☆`300`
- [snarky-snark/home-assistant-variables](https://github.com/snarky-snark/home-assistant-variables) — custom component for declaring and setting ☆`317`
- [thecode/ha-rpi_gpio](https://github.com/thecode/ha-rpi_gpio) — Home Assistant Raspberry Pi GPIO Integration ☆`278`
- [vinteo/hass-opensprinkler](https://github.com/vinteo/hass-opensprinkler) — OpenSprinkler Integration for Home Assistant ☆`265`
- [custom-components/grocy](https://github.com/custom-components/grocy) — Custom Grocy integration for Home Assistant ☆`249`
- [dvd-dev/hilo](https://github.com/dvd-dev/hilo) — Home Assistant Hilo Integration via HACS ☆`257`
- [AlexxIT/DashCast](https://github.com/AlexxIT/DashCast) — DashCast component for Home Assistant ☆`280`
- [tschamm/boschshc-hass](https://github.com/tschamm/boschshc-hass) — component for accessing Bosch Smart Home Controller ☆`241`
- [jason0x43/hacs-hubitat](https://github.com/jason0x43/hacs-hubitat) — A Hubitat integration for Home Assistant ☆`237`
- [twrecked/hass-virtual](https://github.com/twrecked/hass-virtual) — Virtual devices, mock hardware, and physics simulation engines ☆`232`
- [CJNE/ha-myenergi](https://github.com/CJNE/ha-myenergi) — Home Assistant integration for MyEnergi devices ☆`220`
- [h4de5/home-assistant-toshiba_ac](https://github.com/h4de5/home-assistant-toshiba_ac) — Toshiba AC integration into home-assistant.io ☆`210`
- [dahlb/ha_hatch](https://github.com/dahlb/ha_hatch) — Home Assistant Integration for Hatch Rest Mini ☆`200`
- [RogerSelwyn/O365-HomeAssistant](https://github.com/RogerSelwyn/O365-HomeAssistant) — Office 365 integration for Home Assistant ☆`231`
- [JonasPed/homeassistant-eloverblik](https://github.com/JonasPed/homeassistant-eloverblik) — showing data from eloverblik.dk ☆`214`
- [fsaris/home-assistant-zonneplan-one](https://github.com/fsaris/home-assistant-zonneplan-one) — Unofficial Zonneplan integration ☆`193`
- [custom-components/feedparser](https://github.com/custom-components/feedparser) — RSS Feed Integration ☆`185`
- [myhomeiot/DahuaVTO](https://github.com/myhomeiot/DahuaVTO) — Control Dahua VTO/VTH devices from Home Assistant ☆`211`
- [finity69x2/nws_alerts](https://github.com/finity69x2/nws_alerts) — updated version of the nws_alerts ☆`183`
- [pinkywafer/Anniversaries](https://github.com/pinkywafer/Anniversaries) — Anniversary Countdown Sensor for Home Assistant ☆`196`
- [amitfin/retry](https://github.com/amitfin/retry) — Home Assistant Integration with Retry Service ☆`177`
- [home-assistant-HomeWhiz/home-assistant-HomeWhiz](https://github.com/home-assistant-HomeWhiz/home-assistant-HomeWhiz) — devices that can connect to HomeWhiz ☆`166`
- [widewing/ha-toyota-na](https://github.com/widewing/ha-toyota-na) — integration for Toyota Motor (North America) connected services ☆`176`
- [JonasJoKuJonas/homeassistant-WebUntis](https://github.com/JonasJoKuJonas/homeassistant-WebUntis) — access data from Web Untis ☆`157`
- [MichielVanwelsenaere/HomeAutomation.CoDeSys3](https://github.com/MichielVanwelsenaere/HomeAutomation.CoDeSys3) — Home Automation system build in CoDeSys 3 ☆`150`
- [ofalvai/home-assistant-candy](https://github.com/ofalvai/home-assistant-candy) — Unofficial Candy/Haier appliance integration ☆`171`
- [DurgNomis-drol/ha_toyota](https://github.com/DurgNomis-drol/ha_toyota) — Toyota Connected Services integration for Home Assistant. ☆`171`
- [dlarrick/hass-kumo](https://github.com/dlarrick/hass-kumo) — Home Assistant module interfacing with Mitsubishi mini-split units ☆`144`
- [user2684/imou_life](https://github.com/user2684/imou_life) — Home Assistant custom component for controlling Imou devices ☆`165`
- [RobertD502/home-assistant-flair](https://github.com/RobertD502/home-assistant-flair) — Core for Flair pucks, vents, rooms, structures ☆`141`
- [custom-components/zaptec](https://github.com/custom-components/zaptec) — zaptec charger custom component for home assistant ☆`138`
- [gazoodle/gecko-home-assistant](https://github.com/gazoodle/gecko-home-assistant) — integration for devices equipped with Gecko Alliance ☆`137`
- [claudegel/sinope-130](https://github.com/claudegel/sinope-130) — Neviweb130 manage devices connected via a GT130 and wifi devices ☆`134`
- [dahlb/ha_blueair](https://github.com/dahlb/ha_blueair) — Home Assistant Integration for Blueair ☆`133`
- [scaarup/aula](https://github.com/scaarup/aula) — Fetches information from Aula about your children ☆`127`
- [wernerhp/ha.integration.load_shedding](https://github.com/wernerhp/ha.integration.load_shedding) — integration to track your load schedding ☆`130`
- [ClusterM/skykettle-ha](https://github.com/ClusterM/skykettle-ha) — Redmond SkyKettle integration for Home Assistant ☆`135`
- [Wibias/hass-variables](https://github.com/Wibias/hass-variables) — Home Assistant variables component ☆`122`
- [pail23/stiebel_eltron_isg_component](https://github.com/pail23/stiebel_eltron_isg_component) — Stiebel Eltron ISG integration for Home Assistant ☆`110`
- [joleys/niko-home-control-II](https://github.com/joleys/niko-home-control-II) — Home Assistant Custom Integration for Niko Home Control II ☆`112`
- [pilotak/homeassistant-attributes](https://github.com/pilotak/homeassistant-attributes) — Breaks out specified attribute from other entities ☆`112`
- [syssi/xiaomi_raw](https://github.com/syssi/xiaomi_raw) — faciliate the reverse engeneering of Xiaomi MiIO devices ☆`110`
- [trvqhuy/nestup_evn](https://github.com/trvqhuy/nestup_evn) — simple yet efficient to fetch data from EVN Vietnam ☆`100`
- [TECH7Fox/asterisk-hass-integration](https://github.com/TECH7Fox/asterisk-hass-integration) — Asterisk integration for Home Assistant ☆`103`
- [edwork/homeassistant-peloton-sensor](https://github.com/edwork/homeassistant-peloton-sensor) — integration for Peloton: live workout sensors ☆`103`
- [msvisser/remeha_home](https://github.com/msvisser/remeha_home) — Remeha Home integration for Home Assistant ☆`119`
- [ldotlopez/ha-ideenergy](https://github.com/ldotlopez/ha-ideenergy) — ideenergy integration for home-assistant ☆`101`
- [tadasdanielius/daikin_altherma](https://github.com/tadasdanielius/daikin_altherma) — Daikin Altherma custom component for home assistant ☆`101`
- [elad-bar/ha-hpprinter](https://github.com/elad-bar/ha-hpprinter) — HP Printer Integration ☆`115`
- [tybritten/ical-sensor-homeassistant](https://github.com/tybritten/ical-sensor-homeassistant) — an iCal Sensor for Home Assistant ☆`114`
- [djtimca/hagooglewifi](https://github.com/djtimca/hagooglewifi) — Home Assistant integration for Google Wifi systems. ☆`92`
- [jcgoette/baby_buddy_homeassistant](https://github.com/jcgoette/baby_buddy_homeassistant) — provides sensors for Baby Buddy API endpoints. ☆`99`
- [MTrab/danfoss_ally](https://github.com/MTrab/danfoss_ally) — Danfoss Ally integration for Home Assistant ☆`85`
- [Sholofly/lghorizon](https://github.com/Sholofly/lghorizon) — control LG Horizon settop boxes for Ziggo(NL), Magenta(AT), UPC(CH) ☆`86`
- [jeroenterheerdt/HADailySensor](https://github.com/jeroenterheerdt/HADailySensor) — Sensor for Home Assistant that gets reset at midnight ☆`103`
- [PiotrMachowski/Home-Assistant-custom-components-Saver](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Saver) — allows you to save current state ☆`105`
- [JayBlackedOut/hass-nhlapi](https://github.com/JayBlackedOut/hass-nhlapi) — NHL Stats API Integration Into Home Assistant ☆`81`
- [RobertD502/home-assistant-iocare](https://github.com/RobertD502/home-assistant-iocare) — monitoring and controlling Coway Airmega Purifiers ☆`81`
- [freol35241/ltss](https://github.com/freol35241/ltss) — Long time state storage (LTSS) using Timescale DB ☆`99`
- [tykeal/homeassistant-rental-control](https://github.com/tykeal/homeassistant-rental-control) — Rental Control system for Home Assistant ☆`82`
- [custom-components/healthchecksio](https://github.com/custom-components/healthchecksio) — Update and display the status of your healthchecks.io ☆`80`
- [cathiele/homeassistant-goecharger](https://github.com/cathiele/homeassistant-goecharger) — custom_component for controlling the go-eCharger ☆`99`
- [peribeir/homeassistant-rademacher](https://github.com/peribeir/homeassistant-rademacher) — provides access to Rademacher Devices connected ☆`87`
- [HASwitchPlate/openHASP-custom-component](https://github.com/HASwitchPlate/openHASP-custom-component) — Home Assistant custom component for openHASP ☆`72`
- [GuySie/ha-meural](https://github.com/GuySie/ha-meural) — Integration for NETGEAR Meural Canvas digital art frame ☆`72`
- [aex351/home-assistant-neerslag-app](https://github.com/aex351/home-assistant-neerslag-app) — Neerslag app. All-in-one package (Sensors + Card). ☆`89`
- [veista/nilan](https://github.com/veista/nilan) — Nilan integration for Home Assistant ☆`81`
- [CJNE/ha-porscheconnect](https://github.com/CJNE/ha-porscheconnect) — Porsche Connect custom component for Home Assistant ☆`68`
- [kamaradclimber/rte-ecowatt](https://github.com/kamaradclimber/rte-ecowatt) — component for ecowatt api exposed by french company RTE ☆`72`
- [MislavMandaric/home-assistant-vaillant-vsmart](https://github.com/MislavMandaric/home-assistant-vaillant-vsmart) — Vaillant vSMART. ☆`91`
- [erikkastelec/hass-WEM-Portal](https://github.com/erikkastelec/hass-WEM-Portal) — retrieving sensor information from Weishaupt WEM Portal ☆`69`
- [raman325/ha-zoom-automation](https://github.com/raman325/ha-zoom-automation) — Custom component for Zoom. Tracks when you are connected ☆`66`
- [marcelwestrahome/home-assistant-niu-component](https://github.com/marcelwestrahome/home-assistant-niu-component) — niu scooter integration. ☆`75`
- [rwoldberg/ldata-ha](https://github.com/rwoldberg/ldata-ha) — Home Assistant Integration for Leviton LDATA and LWHEM ☆`67`
- [Limych/ha-car_wash](https://github.com/Limych/ha-car_wash) — Car Wash Binary Sensor for Home Assistant ☆`92`
- [swartjean/ha-eskom-loadshedding](https://github.com/swartjean/ha-eskom-loadshedding) — integration to pull Eskom loadshedding status ☆`80`
- [miguelangellv/ha-balance-neto](https://github.com/miguelangellv/ha-balance-neto) — Componente para que calcula el Balance Neto Horario para ☆`67`
- [DeerMaximum/Technische-Alternative-CMI](https://github.com/DeerMaximum/Technische-Alternative-CMI) — Custom integration to read data from a C.M.I. ☆`68`
- [cyberjunky/home-assistant-p2000](https://github.com/cyberjunky/home-assistant-p2000) — tracks P2000 emergency events in The Netherlands. ☆`65`
- [snicker/zwift_hass](https://github.com/snicker/zwift_hass) — Zwift Sensor Integration for HomeAssistant ☆`79`
- [LordBoos/discord_game](https://github.com/LordBoos/discord_game) — get online and game status of Discord users ☆`65`
- [dgomes/ha_erse](https://github.com/dgomes/ha_erse) — Home Assistant Custom Component for ERSE ☆`58`
- [willholdoway/hifiberry](https://github.com/willholdoway/hifiberry) — allow control of HifiberryOS devices using the audiocontrol2 ☆`54`
- [plmilord/Hass.io-custom-component-spaclient](https://github.com/plmilord/Hass.io-custom-component-spaclient) — Home Assistant integration - Spa Client ☆`51`
- [alryaz/hass-lkcomu-interrao](https://github.com/alryaz/hass-lkcomu-interrao) — Inter RAO personal account integration ☆`71`
- [epoplavskis/homeassistant_salus](https://github.com/epoplavskis/homeassistant_salus) — Home Assistant integration with Salus devices ☆`72`
- [Pyhass/Hive-Custom-Component](https://github.com/Pyhass/Hive-Custom-Component) — A custom version of the home assistant hive component ☆`46`
- [sillyfrog/Automate-Pulse-v2](https://github.com/sillyfrog/Automate-Pulse-v2) — Rollease Acmeda Automate Pulse Hub v2 integration ☆`48`
- [twrecked/hass-momentary](https://github.com/twrecked/hass-momentary) — Virtual switches that reset after a delay ☆`48`
- [rrooggiieerr/homeassistant-benqprojector](https://github.com/rrooggiieerr/homeassistant-benqprojector) — integration for BenQ projectors ☆`61`
- [turbokongen/hass-AMS](https://github.com/turbokongen/hass-AMS) — reading AMS through MBus adapter ☆`46`
- [heyajohnny/cryptoinfo](https://github.com/heyajohnny/cryptoinfo) — Provides sensors for all cryptocurrencies supported by CoinGecko ☆`63`
- [djtimca/hasatellitetracker](https://github.com/djtimca/hasatellitetracker) — Upcoming satellite passes from the N2YO API ☆`45`
- [dm82m/hass-Deltasol-KM2](https://github.com/dm82m/hass-Deltasol-KM2) — retrieving sensor information from Resol KM1/KM2 ☆`43`
- [junkfix/config-editor](https://github.com/junkfix/config-editor) — Home Assistant Configuration Editor Helper ☆`56`
- [mattrayner/pod-point-home-assistant-component](https://github.com/mattrayner/pod-point-home-assistant-component) — Pod Point charger status and schedule ☆`41`
- [chises/ha-oilfox](https://github.com/chises/ha-oilfox) — HomeAssistant Sensor for Oilfox ☆`44`
- [fineemb/xiaomi-cloud](https://github.com/fineemb/xiaomi-cloud) — Xiaomi cloud service integration ☆`56`
- [doudz/homeassistant-myjdownloader](https://github.com/doudz/homeassistant-myjdownloader) — myjdownloader integration for home assistant ☆`43`
- [mathieu-mp/homeassistant-intex-spa](https://github.com/mathieu-mp/homeassistant-intex-spa) — Home Assistant integration for Intex Spa ☆`62`
- [Ludy87/ecotrend-ista](https://github.com/Ludy87/ecotrend-ista) — ecotrend-ista Home Assistant Integration ☆`39`
- [stephan192/hochwasserportal](https://github.com/stephan192/hochwasserportal) — integration for Landerubergreifendes Hochwasser Portal ☆`38`
- [hardbyte/ha-evnex](https://github.com/hardbyte/ha-evnex) — cloud-polling component to integrate with an Evnex Charger ☆`36`
- [InTheDaylight14/nginx-proxy-manager-switches](https://github.com/InTheDaylight14/nginx-proxy-manager-switches) — HACs repository that provides switches ☆`36`
- [DSorlov/swemail](https://github.com/DSorlov/swemail) — Swedish Post Delivery integration for Home Assistant ☆`51`
- [claudegel/sinope-1](https://github.com/claudegel/sinope-1) — Neviweb manage devices connected via GT125 ☆`36`
- [gicamm/homeassistant-comelit](https://github.com/gicamm/homeassistant-comelit) — Comelit Hub/Vedo integration, you can connect ☆`33`
- [netsoft-ruidias/ha-custom-component-precoscombustiveis](https://github.com/netsoft-ruidias/ha-custom-component-precoscombustiveis) — Precos dos Combustiveis Online ☆`34`
- [c-st/auto_areas](https://github.com/c-st/auto_areas) — A custom component for Home Assistant which automates your areas. ☆`33`
- [aneeshd/schedule_state](https://github.com/aneeshd/schedule_state) — (HA) sensor that returns a string based on a defined schedule ☆`52`
- [h4de5/home-assistant-vimar](https://github.com/h4de5/home-assistant-vimar) — VIMAR by-me integration into home-assistant.io ☆`51`
- [KoljaWindeler/ics](https://github.com/KoljaWindeler/ics) — Integration that displays the next event of an ics link ☆`55`
- [amitfin/daily_schedule](https://github.com/amitfin/daily_schedule) — Home Assistant Daily Schedule Custom Component ☆`32`
- [thecode/ha-onewire-sysbus](https://github.com/thecode/ha-onewire-sysbus) — Home Assistant 1-Wire via sysbus ☆`30`
- [Vaskivskyi/ha-chroma](https://github.com/Vaskivskyi/ha-chroma) — Control your Chroma-enabled devices from Home Assistant ☆`31`
- [caiosweet/Home-Assistant-custom-components-INGV](https://github.com/caiosweet/Home-Assistant-custom-components-INGV) — INGV - National Institute of Geophysics ☆`30`
- [Pigotka/ha-cc-jablotron-cloud](https://github.com/Pigotka/ha-cc-jablotron-cloud) — HACS custom component for jablotron cloud integration ☆`29`
- [eifinger/hass-weenect](https://github.com/eifinger/hass-weenect) — Homeassistant integration for weenect ☆`29`
- [evilmarty/mjpeg-timelapse](https://github.com/evilmarty/mjpeg-timelapse) — Mjpeg Timelapse integration for Home Assistant ☆`29`
- [Aohzan/ipx800](https://github.com/Aohzan/ipx800) — IPX800 V4 integration for Home-Assistant ☆`27`
- [rytilahti/homeassistant-upnp-availability](https://github.com/rytilahti/homeassistant-upnp-availability) — UPnP Availability sensor for Home Assistant ☆`28`
- [piitaya/home-assistant-qubino-wire-pilot](https://github.com/piitaya/home-assistant-qubino-wire-pilot) — Home Assistant Component for Qubino Wire Pilot ☆`27`
- [lorenzo-deluca/homeassistant-silence](https://github.com/lorenzo-deluca/homeassistant-silence) — Home Assistant Integration for Silence Scooter ☆`28`
- [hass-chargeamps/hass-chargeamps](https://github.com/hass-chargeamps/hass-chargeamps) — Home Assistant Component for Chargeamps ☆`41`
- [zigul/HomeAssistant-CEZdistribuce](https://github.com/zigul/HomeAssistant-CEZdistribuce) — CEZ Distribuce - Home Assistant Sensor ☆`45`
- [mampfes/ha_freeair_connect](https://github.com/mampfes/ha_freeair_connect) — Adds data from FreeAir-Connect to Home Assistant ☆`27`
- [myTselection/telenet_telemeter](https://github.com/myTselection/telenet_telemeter) — Telenet and BASE Telemeter HACS for Belgian ISP Telenet ☆`39`
- [rsnodgrass/hass-xantech](https://github.com/rsnodgrass/hass-xantech) — Xantech Multi-Zone Matrix Audio for Home Assistant ☆`23`
- [jellespijker/home-assistant-ultimaker](https://github.com/jellespijker/home-assistant-ultimaker) — Home-Assistant component for Ultimaker printers ☆`24`
- [eseglem/hass-wattbox](https://github.com/eseglem/hass-wattbox) — Home Assistant WattBox Component ☆`22`
- [Aohzan/hass-polar](https://github.com/Aohzan/hass-polar) — Polar integration for Home Assistant ☆`24`
- [tmonck/clean_up_snapshots](https://github.com/tmonck/clean_up_snapshots) — Service to clean up your snapshots, so you don't manually ☆`23`
- [Kannix2005/homeassistant-selve](https://github.com/Kannix2005/homeassistant-selve) — Home Assistant Custom component to manage Selve devices ☆`23`
- [eifinger/hass-foldingathomecontrol](https://github.com/eifinger/hass-foldingathomecontrol) — Homeassistant integration for FoldingAtHomeControl ☆`22`
- [Aohzan/ipx800v5](https://github.com/Aohzan/ipx800v5) — IPX800 V5 integration for Home-Assistant ☆`23`
- [Limych/ha-narodmon](https://github.com/Limych/ha-narodmon) — Component to integrate Narodmon cloud into Home Assistant ☆`41`
- [ben8p/home-assistant-bunq-balance-sensors](https://github.com/ben8p/home-assistant-bunq-balance-sensors) — provide monetary account balance sensors ☆`21`
- [dcmeglio/homeassistant-petsafe](https://github.com/dcmeglio/homeassistant-petsafe) — Integrate PetSafe Smartfeed feeders an Scoopfree litter ☆`43`
- [Aohzan/ecodevices](https://github.com/Aohzan/ecodevices) — Home Assistant custom component for GCE Eco-Devices ☆`20`
- [masaccio/ha-kingspan-watchman-sensit](https://github.com/masaccio/ha-kingspan-watchman-sensit) — Kingspan Connect Sensor integration ☆`21`
- [rroller/netgear](https://github.com/rroller/netgear) — Netgear Home Assistant Integration ☆`20`
- [mullerdavid/hass_GreeExt](https://github.com/mullerdavid/hass_GreeExt) — Gree Extension for built in integration ☆`20`
- [postlund/dlink_hnap](https://github.com/postlund/dlink_hnap) — Experimental integration supporting D-Link devices ☆`44`
- [Kaptensanders/skolmat](https://github.com/Kaptensanders/skolmat) — Skolmat the food menu in Swedish schools and other institutions ☆`33`
- [daxingplay/home-assistant-vaillant-plus](https://github.com/daxingplay/home-assistant-vaillant-plus) — controlling vSmart in Vaillant+ cn app. ☆`17`
- [claudegel/sinope-gt125](https://github.com/claudegel/sinope-gt125) — Sinope manage Sinope devices directly via the GT125 gateway ☆`18`
- [jbouwh/ha-elro-connects](https://github.com/jbouwh/ha-elro-connects) — Elro Connects K1 for Home Assistant via HACS ☆`18`
- [djtimca/harocketlaunchlive](https://github.com/djtimca/harocketlaunchlive) — Next five rocket launches ☆`18`
- [itchannel/tdarr_ha](https://github.com/itchannel/tdarr_ha) — Tdarr Home Assistant Integration ☆`32`
- [firstof9/ha-openei](https://github.com/firstof9/ha-openei) — OpenEI integration for Home Assistant ☆`17`
- [herikw/home-assistant-custom-components](https://github.com/herikw/home-assistant-custom-components) — Atag One Custom components for Home-Assistant ☆`17`
- [amaximus/anniversary](https://github.com/amaximus/anniversary) — Anniversary integration for Home Assistant ☆`17`
- [martindybal/taphome-homeassistant](https://github.com/martindybal/taphome-homeassistant) — TapHome integration into Home Assistant. ☆`17`
- [boralyl/steam-wishlist](https://github.com/boralyl/steam-wishlist) — integration that monitors games on sale on your Steam wishlist. ☆`37`
- [kesteraernoudt/dobiss](https://github.com/kesteraernoudt/dobiss) — Custom Home Assistant Integration for the Dobiss NXT platform ☆`17`
- [benleb/sureha](https://github.com/benleb/sureha) — SureHA monitor & control your Sure Petcare devices via Home Assistant ☆`37`
- [FaserF/ha-rewe](https://github.com/FaserF/ha-rewe) — Rewe Discounts Homeassistant Integration ☆`16`
- [lociii/homeassistant-overwolf-status](https://github.com/lociii/homeassistant-overwolf-status) — handles game events from Overwolf and broadcasts ☆`16`
- [Petro31/ha-integration-multizone-controller](https://github.com/Petro31/ha-integration-multizone-controller) — Integration that creates a multi-zone ☆`16`
- [Limych/ha-snowtire](https://github.com/Limych/ha-snowtire) — sensor to predict if it's time to change car tires from summer ☆`37`
- [lindell/home-assistant-svt-play](https://github.com/lindell/home-assistant-svt-play) — Play SVT Play videos and channels via home assistant ☆`33`
- [alryaz/hass-hekr-component](https://github.com/alryaz/hass-hekr-component) — Hekr integration using python-hekr ☆`36`
- [itchannel/apex-ha](https://github.com/itchannel/apex-ha) — Local Neptune Apex HA Integration (Aquarium Controller) ☆`34`
- [syssi/nextbike](https://github.com/syssi/nextbike) — Nextbike integration for Home Assistant ☆`26`
- [sergeylysov/sst_cloud](https://github.com/sergeylysov/sst_cloud) — Unofficial SST Cloud integration for Home Assistant ☆`34`
- [gregoryduckworth/GoogleGeocode-HASS](https://github.com/gregoryduckworth/GoogleGeocode-HASS) — Google Location for HASS using the Google Geocode ☆`23`
- [Pouzor/freebox_player](https://github.com/Pouzor/freebox_player) — enable to remote Freebox Player ☆`22`
- [dave-code-ruiz/uhomeuponor](https://github.com/dave-code-ruiz/uhomeuponor) — connect with Uhome Uponor Smatrix App ☆`26`
- [ptimatth/GeorideHA](https://github.com/ptimatth/GeorideHA) — GeoRide integration for Home Assistant ☆`25`
- [GuilleGF/hassio-ovh](https://github.com/GuilleGF/hassio-ovh) — OVH DynHost Updater Component ☆`23`
- [plamish/xcomfort](https://github.com/plamish/xcomfort) — Eaton xComfort SHC integration for Home Assistant ☆`26`
- [HCookie/Webhook-Service-home-assistant](https://github.com/HCookie/Webhook-Service-home-assistant) — Add a Webhook service to HomeAssistant. ☆`25`
- [tefinger/hass-brematic](https://github.com/tefinger/hass-brematic) — Custom component for Home Assistant to support Brematic devices ☆`20`
- [greghesp/ha-evonic](https://github.com/greghesp/ha-evonic) — Unofficial Evonic Fire integration for Home Assistant ☆`20`
- [LaggAt/ha-jokes](https://github.com/LaggAt/ha-jokes) — Home Assistant Sensor providing a random joke every minute. ☆`23`
- [lociii/homeassistant-csgo](https://github.com/lociii/homeassistant-csgo) — CS:GO gamestate reporting to Home Assistant ☆`22`
- [toreamun/victorsmartkill-homeassistant](https://github.com/toreamun/victorsmartkill-homeassistant) — integration for Victor Smart-Kill WI-FI ☆`22`
- [HrGaertner/HA-vent-optimization](https://github.com/HrGaertner/HA-vent-optimization) — integration for minimizing heat loss through ☆`18`
- [JurajNyiri/HomeAssistant-qBitTorrentAlternativeSpeed](https://github.com/JurajNyiri/HomeAssistant-qBitTorrentAlternativeSpeed) — Adds ability to switch alternative ☆`16`
- [NickM-27/swatch-hass-integration](https://github.com/NickM-27/swatch-hass-integration) — Integration For Swatch: Color detection in images ☆`16`
- [lindell/home-assistant-tv4-play](https://github.com/lindell/home-assistant-tv4-play) — Play videos from the Swedish channel 4 ☆`20`
- [bacco007/sensor.opennem](https://github.com/bacco007/sensor.opennem) — OpenNEM Sensor for Home Assistant ☆`19`
- [custom-components/sensor.nintendo_wishlist](https://github.com/custom-components/sensor.nintendo_wishlist) — sensor that monitors a Nintendo Switch wish ☆`19`
- [tinuva/ha-coct-loadshedding](https://github.com/tinuva/ha-coct-loadshedding) — Fetches loadshedding data from City of Cape Town ☆`19`
- [PiotrMachowski/Home-Assistant-custom-components-Antistorm](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Antistorm) — uses official API to get ☆`17`

<a id="integrations--presence"></a>
**Presence**

- [agittins/bermuda](https://github.com/agittins/bermuda) — Bermuda Bluetooth/BLE Triangulation / Trilateration ☆`2,195`
- [ESPresense/ESPresense](https://github.com/ESPresense/ESPresense) — ESP32 nodes for indoor positioning ☆`1,554`
- [slashback100/presence_simulation](https://github.com/slashback100/presence_simulation) — Home Assistant Presence Simulation ☆`1,105`
- [gcobb321/icloud3](https://github.com/gcobb321/icloud3) — Device tracker using Apple iCloud account & HA Mobile App data ☆`963`
- [mudape/iphonedetect](https://github.com/mudape/iphonedetect) — detect iPhones connected to local LAN, even if the phone ☆`664`
- [AlexandrErohin/home-assistant-flightradar24](https://github.com/AlexandrErohin/home-assistant-flightradar24) — Flightradar24 integration ☆`586`
- [custom-components/places](https://github.com/custom-components/places) — Component to integrate with OpenStreetMap Reverse Geocode ☆`223`
- [sbabcock23/hass-tryfi](https://github.com/sbabcock23/hass-tryfi) — Home Assistant integration for TryFi Dog Collar GPS monitoring. ☆`83`
- [juacas/zte_tracker](https://github.com/juacas/zte_tracker) — Device tracker for ZTE Routers in Home Assistant ☆`44`
- [cyberjunky/home-assistant-arpscan_tracker](https://github.com/cyberjunky/home-assistant-arpscan_tracker) — tracks devices using the arp-scan liinux ☆`41`
- [geoffreylagaisse/Hass-Microsoft-Graph](https://github.com/geoffreylagaisse/Hass-Microsoft-Graph) — Microsoft Graph API Presence Integration ☆`34`

<a id="integrations--security"></a>
**Security**

- [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo) — Easy to use alarm system integration for Home Assistant ☆`2,392`
- [iMicknl/ha-nest-protect](https://github.com/iMicknl/ha-nest-protect) — Nest Protect integration. This will allow you to integrate ☆`503`
- [FutureTense/keymaster](https://github.com/FutureTense/keymaster) — Home Assistant integration for managing Z-Wave enabled locks ☆`354`
- [amitfin/oref_alert](https://github.com/amitfin/oref_alert) — Israeli Oref Alerts ☆`214`
- [pyalarmdotcom/alarmdotcom](https://github.com/pyalarmdotcom/alarmdotcom) — allow to interface with Alarm.com ☆`169`
- [guerrerotook/securitas-direct-new-api](https://github.com/guerrerotook/securitas-direct-new-api) — contains the new securitas direct API that can ☆`140`
- [davesmeghead/visonic](https://github.com/davesmeghead/visonic) — Visonic Custom Component for integration with Home Assistant ☆`112`
- [kukulich/home-assistant-jablotron100](https://github.com/kukulich/home-assistant-jablotron100) — JABLOTRON 100+ alarm system ☆`105`
- [gjohansson-ST/sector](https://github.com/gjohansson-ST/sector) — Integration to Sector Alarm for Home Assistant ☆`63`
- [konnected-io/noonlight-hass](https://github.com/konnected-io/noonlight-hass) — HomeAssistant integration for Noonlight ☆`78`
- [caronc/ha-ultrasync](https://github.com/caronc/ha-ultrasync) — integration (installable through HACS) for Interlogix ZeroWire ☆`40`
- [idodov/RedAlert](https://github.com/idodov/RedAlert) — Israeli Red Alert Service for Home Assistant ☆`62`
- [alryaz/hass-pik-intercom](https://github.com/alryaz/hass-pik-intercom) — PIK intercom ☆`63`
- [alryaz/hass-pandora-cas](https://github.com/alryaz/hass-pandora-cas) — Pandora car alarm and telemetry ☆`61`
- [augustas2/eldes](https://github.com/augustas2/eldes) — Home Assistant custom component for Eldes Alarm system ☆`23`
- [turbulator/pandora-cas](https://github.com/turbulator/pandora-cas) — Home Assistant custom component for Pandora Car Alarm System ☆`49`

<a id="integrations--transport"></a>
**Transport**

- [hasl-sensor/integration](https://github.com/hasl-sensor/integration) — Swedish Public Transport Sensor (HASL) ☆`52`
- [bremor/public_transport_victoria](https://github.com/bremor/public_transport_victoria) — retrieving departure times for Public Transport ☆`50`
- [morosanmihail/HA-LondonTfL](https://github.com/morosanmihail/HA-LondonTfL) — Simple sensor to retrieve departures from Transport ☆`43`
- [amaximus/bkk_stop](https://github.com/amaximus/bkk_stop) — HomeAssistant custom component for Budapest public transportation ☆`43`
- [make-all/metlink-nz](https://github.com/make-all/metlink-nz) — Metlink Wellington Public Transport integration for Home Assistant ☆`18`
- [droso-hass/idfm](https://github.com/droso-hass/idfm) — Ile-de-France transit ☆`32`
- [fermartv/emt_madrid](https://github.com/fermartv/emt_madrid) — Custom sensor to have the arrival time of the EMT Madrid buses ☆`25`
- [TekniskSupport/home-assistant-resrobot](https://github.com/TekniskSupport/home-assistant-resrobot) — Get departure times for swedish public ☆`18`

<a id="integrations--vacuums"></a>
**Vacuums**

- [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) — Cloud replacement for vacuum robots enabling local-only operation ☆`10,113`
- [Tasshack/dreame-vacuum](https://github.com/Tasshack/dreame-vacuum) — integration for Dreame robot vacuums with map support ☆`2,343`
- [PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) — Cloud map ☆`1,439`
- [mikey0000/Mammotion-HA](https://github.com/mikey0000/Mammotion-HA) — Home Assistant integration for Mammotion lawn mowers ☆`566`
- [sander1988/Indego](https://github.com/sander1988/Indego) — Home Assistant Custom Component for Bosch Indego Lawn Mower ☆`105`
- [Jezza34000/homeassistant_weback_component](https://github.com/Jezza34000/homeassistant_weback_component) — Control vacuum using Weback app ☆`39`
- [marotoweb/home-assistant-vacuum-viomise](https://github.com/marotoweb/home-assistant-vacuum-viomise) — Hacky support for Viomi SE (V-RVCLM21A) ☆`24`
- [definitio/ha-sox](https://github.com/definitio/ha-sox) — A Home Assistant integration to turn your vacuum into an audio player. ☆`26`

<a id="integrations--waste"></a>
**Waste**

- [mampfes/hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) — Garbage collection schedule framework ☆`2,350`
- [robbrad/UKBinCollectionData](https://github.com/robbrad/UKBinCollectionData) — UK Council Bin Collection Data Parser Outputting Bin Data ☆`374`
- [pippyn/Home-Assistant-Sensor-Afvalbeheer](https://github.com/pippyn/Home-Assistant-Sensor-Afvalbeheer) — Dutch and Belgian waste collection sensors ☆`386`
- [xirixiz/homeassistant-afvalwijzer](https://github.com/xirixiz/homeassistant-afvalwijzer) — Provides sensors for some Dutch waste collectors ☆`256`
- [heyajohnny/afvalinfo](https://github.com/heyajohnny/afvalinfo) — Provides sensors for multiple Dutch waste collectors. ☆`119`
- [olibos/HomeAssistant-RecycleApp](https://github.com/olibos/HomeAssistant-RecycleApp) — Waste collection & recycling park schedules for Belgium ☆`62`
- [amaximus/fkf-garbage-collection](https://github.com/amaximus/fkf-garbage-collection) — FKF Budapest Garbage Collection ☆`27`
- [cyberjunky/home-assistant-hvcgroep](https://github.com/cyberjunky/home-assistant-hvcgroep) — fetches garbage pickup dates for parts ☆`23`
- [custom-components/sensor.stadtreinigung_hamburg](https://github.com/custom-components/sensor.stadtreinigung_hamburg) — Stadtreinigung Hamburg - get garbage ☆`31`

<a id="integrations--water"></a>
**Water**

- [altmenorg/HAsmartirrigation](https://github.com/altmenorg/HAsmartirrigation) — Smart Irrigation custom component for Home Assistant ☆`575`
- [rgc99/irrigation_unlimited](https://github.com/rgc99/irrigation_unlimited) — Irrigation controller for Home Assistant ☆`472`
- [petergridge/Irrigation-V5](https://github.com/petergridge/Irrigation-V5) — Irrigation custom component for Home Assistant ☆`117`
- [sh00t2kill/dolphin-robot](https://github.com/sh00t2kill/dolphin-robot) — Maytronics Dolphin pool cleaner ☆`83`
- [tomasmcguinness/homeassistant-mixergy](https://github.com/tomasmcguinness/homeassistant-mixergy) — Add support for Mixergy's smart water tank ☆`42`
- [rsnodgrass/hass-poolmath](https://github.com/rsnodgrass/hass-poolmath) — Pool Math for Home Assistant ☆`45`

<a id="integrations--weather"></a>
**Weather**

- [Pirate-Weather/pirate-weather-ha](https://github.com/Pirate-Weather/pirate-weather-ha) — Replacement for the default Dark Sky integration ☆`580`
- [cytech/Home-Assistant-wundergroundpws](https://github.com/cytech/Home-Assistant-wundergroundpws) — Personal weather station data ☆`371`
- [FL550/dwd_weather](https://github.com/FL550/dwd_weather) — Deutscher Wetterdienst integration for Home-Assistant ☆`381`
- [bremor/bureau_of_meteorology](https://github.com/bremor/bureau_of_meteorology) — retrieving weather information from the Bureau ☆`299`
- [IATkachenko/HA-YandexWeather](https://github.com/IATkachenko/HA-YandexWeather) — Yandex weather intergration for Home Assistant ☆`224`
- [golles/ha-knmi](https://github.com/golles/ha-knmi) — integrates KNMI weather service (via Weerlive.nl) ☆`168`
- [custom-components/weatheralerts](https://github.com/custom-components/weatheralerts) — integration that gives you a sensor with weather ☆`161`
- [mawinkler/astroweather](https://github.com/mawinkler/astroweather) — Asynchronous Astro Weather Forecast for Home Assistant ☆`162`
- [fineemb/Colorfulclouds-weather](https://github.com/fineemb/Colorfulclouds-weather) — ColorfulClouds weather integration ☆`157`
- [Limych/ha-gismeteo](https://github.com/Limych/ha-gismeteo) — Gismeteo Weather Provider for Home Assistant ☆`164`
- [hg1337/homeassistant-dwd](https://github.com/hg1337/homeassistant-dwd) — integrates weather data (measurements and forecasts) ☆`137`
- [petergridge/openweathermaphistory](https://github.com/petergridge/openweathermaphistory) — sensor that uses the OpenWeatherMap API to get ☆`78`
- [caiosweet/Home-Assistant-custom-components-DPC-Alert](https://github.com/caiosweet/Home-Assistant-custom-components-DPC-Alert) — Italian Civil Protection weather ☆`64`
- [GuyKh/ims-custom-component](https://github.com/GuyKh/ims-custom-component) — Israel Meteorological Service (IMS) integration component ☆`61`
- [tlskinneriv/awnet_local](https://github.com/tlskinneriv/awnet_local) — Enables local support for Ambient Weather personal weather ☆`42`
- [Danieldiazi/homeassistant-meteogalicia](https://github.com/Danieldiazi/homeassistant-meteogalicia) — integration that gives you weather info ☆`22`
- [pilotak/homeassistant-clientraw](https://github.com/pilotak/homeassistant-clientraw) — Clientraw weather parser (clientraw.txt) ☆`19`
- [PiotrMachowski/Home-Assistant-custom-components-Burze.dzis.net](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Burze.dzis.net) — uses official API to get ☆`42`
## Tools

- [home-assistant/core](https://github.com/home-assistant/core) — Open source home automation that puts local control and privacy ☆`92,761`
- [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) — Control the system from AI assistants ☆`8,294`
- [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) — Visual editor for ESPHome displays ☆`1,171`
- [esphome/esp-web-tools](https://github.com/esphome/esp-web-tools) — Flash ESP devices in the browser ☆`709`
- [dummylabs/thewatchman](https://github.com/dummylabs/thewatchman) — keep track of missing entities and actions in your config files ☆`707`
- [jcwillox/hass-auto-backup](https://github.com/jcwillox/hass-auto-backup) — Improved Backup Service that can Automatically Remove ☆`468`
- [danielperna84/hass-configurator](https://github.com/danielperna84/hass-configurator) — Configuration UI for Home Assistant ☆`338`
- [philhawthorne/ha-dockermon](https://github.com/philhawthorne/ha-dockermon) — NodeJS RESTful API which can be used to report the state ☆`287`
- [robmarkcole/HASS-data-detective](https://github.com/robmarkcole/HASS-data-detective) — Explore and analyse your Home Assistant data ☆`208`
## Voice

- [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) — Local voice satellite on an Echo Dot ☆`1,784`
- [wilbowes/EchoMuse](https://github.com/wilbowes/EchoMuse) — Local voice assistant for old Echo devices ☆`1,648`
- [jekalmin/extended_openai_conversation](https://github.com/jekalmin/extended_openai_conversation) — Conversation agent that controls devices ☆`1,465`
- [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) — Local voice firmware for the Echo Show 5 ☆`1,009`
- [esphome/home-assistant-voice-pe](https://github.com/esphome/home-assistant-voice-pe) — Home Assistant Voice PE ☆`792`
- [ITSpecialist111/ai_automation_suggester](https://github.com/ITSpecialist111/ai_automation_suggester) — Suggests automations for new devices with AI ☆`815`
- [OHF-Voice/wyoming-faster-whisper](https://github.com/OHF-Voice/wyoming-faster-whisper) — Wyoming server for speech to text ☆`422`
- [OHF-Voice/wyoming-piper](https://github.com/OHF-Voice/wyoming-piper) — Wyoming protocol server for Piper text to speech system ☆`231`
- [Blear/HassLife](https://github.com/Blear/HassLife) — Control devices from Tmall Genie, Xiaoai, and Xiaodu speakers ☆`221`
- [rhasspy/wyoming-openwakeword](https://github.com/rhasspy/wyoming-openwakeword) — Wyoming server for wake word detection ☆`210`
- [definitio/ha-rhvoice](https://github.com/definitio/ha-rhvoice) — integration for RHVoice - a local text-to-speech engine. ☆`54`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. [home-assistant/core](https://github.com/home-assistant/core) — Open source home automation that puts local control and privacy ☆`92,761`
1. [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) — NVR with realtime local object detection for IP cameras ☆`38,259`
1. [arendst/Tasmota](https://github.com/arendst/Tasmota) — Alternative firmware for ESP8266 and ESP32 based devices with easy ☆`25,062`
1. [XiaoMi/ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home) — Xiaomi Home Integration for Home Assistant ☆`22,408`
1. [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) — Zigbee to MQTT bridge, get rid of your proprietary Zigbee ☆`15,895`
1. [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) — Low-latency camera streaming gateway ☆`14,817`
1. [esphome/esphome](https://github.com/esphome/esphome) — ESPHome is a system to control your ESP32, ESP8266, BK72xx, RP2040 ☆`12,247`
1. [Hypfer/Valetudo](https://github.com/Hypfer/Valetudo) — Cloud replacement for vacuum robots enabling local-only operation ☆`10,113`
1. [francescopace/espectre](https://github.com/francescopace/espectre) — Wi-Fi motion sensing for ESP32 ☆`9,942`
1. [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) — Control the system from AI assistants ☆`8,294`
1. [hacs/integration](https://github.com/hacs/integration) — HACS gives you a powerful UI to handle downloads of all your custom ☆`7,901`
1. [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) — Xiaomi devices over Wi-Fi, BLE, and Zigbee ☆`6,292`
1. [koush/scrypted](https://github.com/koush/scrypted) — Video integration and automation platform ☆`6,078`
1. [CCOSTAN/Home-AssistantConfig](https://github.com/CCOSTAN/Home-AssistantConfig) — Working configuration from Carlo Costanzo and the Bear ☆`5,340`
1. [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) — Build a beautiful Home Assistant dashboard easily ☆`5,315`
1. [Clooos/Bubble-Card](https://github.com/Clooos/Bubble-Card) — Bubble Card is a minimalist and customizable card collection ☆`4,779`
1. [1technophile/OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) — MQTT gateway for 433MHz, IR, and BLE ☆`4,136`
1. [home-assistant/android](https://github.com/home-assistant/android) — Home Assistant Companion for Android ☆`4,112`
1. [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) — local handling for Tuya devices ☆`4,044`
1. [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card) — Minimalistic graph card for Home Assistant Lovelace UI ☆`3,929`
1. [make-all/tuya-local](https://github.com/make-all/tuya-local) — Local support for Tuya devices in Home Assistant ☆`3,827`
1. [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) — Adaptive Lighting custom component for Home Assistant ☆`3,615`
1. [music-assistant/server](https://github.com/music-assistant/server) — Library manager for music and speakers ☆`3,429`
1. [AlexxIT/SonoffLAN](https://github.com/AlexxIT/SonoffLAN) — Control Sonoff Devices with eWeLink (original) firmware over LAN ☆`3,366`
1. [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite) — Turns an Android device into a kiosk ☆`3,226`
1. [matt8707/ha-fusion](https://github.com/matt8707/ha-fusion) — Modern, fast custom dashboard ☆`3,022`
1. [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) — integration to manage climate systems, TVs, fans and lights ☆`2,878`
1. [AlexxIT/XiaomiGateway3](https://github.com/AlexxIT/XiaomiGateway3) — Local control for Xiaomi and Aqara gateways ☆`2,817`
1. [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) — My homeassistant addons ☆`2,671`
1. [custom-cards/button-card](https://github.com/custom-cards/button-card) — Lovelace button-card for home assistant ☆`2,544`
1. [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) — A Home Assistant Integration for Bambu Lab Printers ☆`2,505`
1. [home-assistant/iOS](https://github.com/home-assistant/iOS) — Home Assistant for Apple platforms ☆`2,438`
1. [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo) — Easy to use alarm system integration for Home Assistant ☆`2,392`
1. [mampfes/hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) — Garbage collection schedule framework ☆`2,350`
1. [Tasshack/dreame-vacuum](https://github.com/Tasshack/dreame-vacuum) — integration for Dreame robot vacuums with map support ☆`2,343`
1. [home-assistant/apps](https://github.com/home-assistant/apps) — The official Apps repository for Home Assistant ☆`2,286`
1. [custom-components/ble_monitor](https://github.com/custom-components/ble_monitor) — BLE monitor for passive BLE sensors ☆`2,257`
1. [AlexxIT/WebRTC](https://github.com/AlexxIT/WebRTC) — Real-time camera streams over WebRTC ☆`2,220`
1. [agittins/bermuda](https://github.com/agittins/bermuda) — Bermuda Bluetooth/BLE Triangulation / Trilateration ☆`2,195`
1. [UI-Lovelace-Minimalist/UI](https://github.com/UI-Lovelace-Minimalist/UI) — UI-Lovelace-Minimalist is a "theme" for HomeAssistant ☆`2,100`
1. [dwainscheeren/dwains-lovelace-dashboard](https://github.com/dwainscheeren/dwains-lovelace-dashboard) — fully auto generating UI dashboard ☆`2,091`
1. [JurajNyiri/HomeAssistant-Tapo-Control](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control) — Control for Tapo cameras as a component ☆`2,090`
1. [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) — Official Zigbee2MQTT Home Assistant add-on ☆`2,046`
1. [frenck/home-assistant-config](https://github.com/frenck/home-assistant-config) — My configuration, a bit different that others:) ☆`2,045`
1. [AlexxIT/YandexStation](https://github.com/AlexxIT/YandexStation) — Control Yandex Station and other Alice devices ☆`2,037`
1. [frenck/spook](https://github.com/frenck/spook) — A scary powerful toolbox for Home Assistant ☆`2,019`
1. [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) — allow control of Amazon Alexa devices ☆`2,018`
1. [basnijholt/home-assistant-config](https://github.com/basnijholt/home-assistant-config) — Personal config with documented automations ☆`1,980`
1. [wuwentao/midea_ac_lan](https://github.com/wuwentao/midea_ac_lan) — Auto-configure and then control your Midea M-Smart devices ☆`1,968`
1. [PiotrMachowski/lovelace-xiaomi-vacuum-map-card](https://github.com/PiotrMachowski/lovelace-xiaomi-vacuum-map-card) — Controls map-based robot vacuums ☆`1,965`
1. [arsaboo/homeassistant-config](https://github.com/arsaboo/homeassistant-config) — Personal configuration ☆`1,965`
1. [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) — Add CSS styles to (almost) any lovelace card ☆`1,871`
1. [thomasloven/hass-browser_mod](https://github.com/thomasloven/hass-browser_mod) — integration to turn your browser into a controllable ☆`1,863`
1. [thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities) — Automatically populate the entities-list of cards ☆`1,848`
1. [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) — Local voice satellite on an Echo Dot ☆`1,784`
1. [kalkih/mini-media-player](https://github.com/kalkih/mini-media-player) — Minimalistic media card for Home Assistant Lovelace UI ☆`1,736`
1. [hassio-addons/repository](https://github.com/hassio-addons/repository) — Home Assistant Community Apps ☆`1,720`
1. [leukipp/touchkio](https://github.com/leukipp/touchkio) — Touch panel kiosk for a Linux device ☆`1,720`
1. [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) — calculate estimated power consumption of lights ☆`1,671`
1. [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) — Control devices by mapping them onto an SVG ☆`1,667`
1. [wilbowes/EchoMuse](https://github.com/wilbowes/EchoMuse) — Local voice assistant for old Echo devices ☆`1,648`
1. [KartoffelToby/better_thermostat](https://github.com/KartoffelToby/better_thermostat) — Extra features for thermostatic radiator valves ☆`1,609`
1. [homeassistant-apps/app-cloudflared](https://github.com/homeassistant-apps/app-cloudflared) — Remote access without opening ports ☆`1,600`
1. [ESPresense/ESPresense](https://github.com/ESPresense/ESPresense) — ESP32 nodes for indoor positioning ☆`1,554`
1. [valentinfrlch/ha-llmvision](https://github.com/valentinfrlch/ha-llmvision) — Visual intelligence for your home. ☆`1,543`
1. [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) — Detects appliance cycles from a smart plug ☆`1,535`
1. [mbillow/localthings](https://github.com/mbillow/localthings) — Control Samsung appliances on the local network ☆`1,527`
1. [geekofweek/homeassistant](https://github.com/geekofweek/homeassistant) — Example Home Assistant Configs ☆`1,493`
1. [EPMatt/awesome-ha-blueprints](https://github.com/EPMatt/awesome-ha-blueprints) — curated collection of automation blueprints. ☆`1,484`
1. [jekalmin/extended_openai_conversation](https://github.com/jekalmin/extended_openai_conversation) — Conversation agent that controls devices ☆`1,465`
1. [jakowenko/double-take](https://github.com/jakowenko/double-take) — UI for facial recognition training ☆`1,448`
1. [PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor](https://github.com/PiotrMachowski/Home-Assistant-custom-components-Xiaomi-Cloud-Map-Extractor) — Cloud map ☆`1,439`
1. [fuatakgun/eufy_security](https://github.com/fuatakgun/eufy_security) — integration to manage Eufy Security devices as cameras, home ☆`1,415`
1. [Clooos/Home-Assistant-Mobile-First](https://github.com/Clooos/Home-Assistant-Mobile-First) — Minimal mobile-first dashboard ☆`1,395`
1. [Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d) — 3D floor plan you draw and control ☆`1,372`
1. [alexpfau/calendar-card-pro](https://github.com/alexpfau/calendar-card-pro) — sleek and highly customizable calendar card ☆`1,353`
1. [ollo69/ha-smartthinq-sensors](https://github.com/ollo69/ha-smartthinq-sensors) — SmartThinQ LG devices ☆`1,335`
1. [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) — Frigate integration for Home Assistant ☆`1,323`
1. [jmcollin78/versatile_thermostat](https://github.com/jmcollin78/versatile_thermostat) — full featured Thermostat: presets, window, motion ☆`1,321`
1. [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) — Battery state card for Home Assistant ☆`1,299`
1. [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) — Links multiple home-assistant instances ☆`1,297`
1. [nielsfaber/scheduler-card](https://github.com/nielsfaber/scheduler-card) — HA Lovelace card for control of scheduler entities ☆`1,294`
1. [klaasnicolaas/home-assistant-glow](https://github.com/klaasnicolaas/home-assistant-glow) — The power of energy measurements in your house ☆`1,284`
1. [denysdovhan/vacuum-card](https://github.com/denysdovhan/vacuum-card) — Vacuum cleaner card for Home Assistant Lovelace UI ☆`1,275`
1. [banto6/haier](https://github.com/banto6/haier) — Haier smart home appliances ☆`1,268`
1. [thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card) — Get more control over the placement of cards. ☆`1,267`
1. [dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card) — A comprehensive camera card for Home Assistant ☆`1,238`
1. [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) — integration to provide battery details of devices ☆`1,236`
1. [flixlix/power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus) — power distribution card inspired by the official Energy ☆`1,227`
1. [custom-components/pyscript](https://github.com/custom-components/pyscript) — Pyscript adds rich Python scripting to HASS ☆`1,201`
1. [christiaangoossens/hass-oidc-auth](https://github.com/christiaangoossens/hass-oidc-auth) — OpenID Connect authentication provider ☆`1,199`
1. [koosoli/ESPHomeDesigner](https://github.com/koosoli/ESPHomeDesigner) — Visual editor for ESPHome displays ☆`1,171`
1. [thomluther/ha-anker-solix](https://github.com/thomluther/ha-anker-solix) — Home Assistant integration for Anker Solix Power devices ☆`1,146`
1. [elax46/custom-brand-icons](https://github.com/elax46/custom-brand-icons) — Custom brand icons for Home Assistant ☆`1,134`
1. [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote) — Apple TV, Amazon Fire TV, Chromecast, Homatics, NVIDIA Shield ☆`1,121`
1. [dext0r/yandex_smart_home](https://github.com/dext0r/yandex_smart_home) — Control devices through Alice or Marusia ☆`1,106`
1. [slashback100/presence_simulation](https://github.com/slashback100/presence_simulation) — Home Assistant Presence Simulation ☆`1,105`
1. [wessamlauf/homeassistant-frosted-glass-themes](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) — Beautiful and modern Theme ☆`1,086`
1. [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) — Energy card drawn in 2.5D ☆`1,083`
1. [cgiesche/streamdeck-homeassistant](https://github.com/cgiesche/streamdeck-homeassistant) — Control devices from a Stream Deck ☆`1,066`


---

## 🌱 50 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. [ananyevgv/esphome-components](https://github.com/ananyevgv/esphome-components) — ESPHome component MQ sensor ☆`6`
1. [cyberjunky/home-assistant-toon_boilerstatus](https://github.com/cyberjunky/home-assistant-toon_boilerstatus) — reads and displays the boiler status values ☆`14`
1. [hostcc/esphome-component-dynamic-on-time](https://github.com/hostcc/esphome-component-dynamic-on-time) — ESPHome: Dynamic 'on-time' component ☆`9`
1. [Nyaran/myjdownloader-card](https://github.com/Nyaran/myjdownloader-card) — displays downloads information provided by the MyJDownloader ☆`14`
1. [CM000n/qss](https://github.com/CM000n/qss) — QuestDB State Storage (QSS) store entity states inside a QuestDB. ☆`12`
1. [n-IA-hane/esphome-voip-stack](https://github.com/n-IA-hane/esphome-voip-stack) — SIP phone component for ESPHome and ESP32: SIP/SDP/RTP ☆`14`
1. [dzikus/esphome-omron](https://github.com/dzikus/esphome-omron) — ESPHome component for Omron Bluetooth blood pressure monitors ☆`4`
1. [rrooggiieerr/homeassistant-xyscreens](https://github.com/rrooggiieerr/homeassistant-xyscreens) — integration for XY Screens, See Max (and others?) ☆`6`
1. [tamaygz/ha-catalunya-beaches](https://github.com/tamaygz/ha-catalunya-beaches) — Provides realtime catalan beach & bathing data from gencat ☆`1`
1. [hencou/esphome_components](https://github.com/hencou/esphome_components) — ESPHome external components: Itho ventilation, MiLight/MiBoxer ☆`1`
1. [Kleinrotti/hass-senertec](https://github.com/Kleinrotti/hass-senertec) — integration for Senertec energy units. ☆`3`
1. [killer0071234/ha-hiq](https://github.com/killer0071234/ha-hiq) — HIQ-Home Integration for Home Assistant HACS Store ☆`6`
1. [dougrathbone/cgateweb-homeassistant](https://github.com/dougrathbone/cgateweb-homeassistant) — add-on: Bridge Clipsal C-Bus lighting systems ☆`6`
1. [frozenwizard/onlylocklock](https://github.com/frozenwizard/onlylocklock) — Custom entity rows that prevent users from unlocking a lock ☆`4`
1. [sopelj/lovelace-kanji-clock-card](https://github.com/sopelj/lovelace-kanji-clock-card) — simple clock widget using Japanese Kanji for date ☆`4`
1. [dzikus/esphome-oclean](https://github.com/dzikus/esphome-oclean) — ESPHome component for Oclean toothbrushes: battery, dock state ☆`2`
1. [jobvk/Home-Assistant-Windcentrale](https://github.com/jobvk/Home-Assistant-Windcentrale) — Provides sensors for multiple wind turbines ☆`14`
1. [muhlba91/onyx-homeassistant-integration](https://github.com/muhlba91/onyx-homeassistant-integration) — (HACS) integration for Hella's ONYX.CENTER ☆`13`
1. [boralyl/kodi-recently-added](https://github.com/boralyl/kodi-recently-added) — feed recently added tv shows and movies to the "Upcoming ☆`13`
1. [metbril/home-assistant-brandstofprijzen](https://github.com/metbril/home-assistant-brandstofprijzen) — component for fuel prices from United Consumers ☆`10`
1. [cyberjunky/home-assistant-ttn_gateway](https://github.com/cyberjunky/home-assistant-ttn_gateway) — components reads statistics from a The Things ☆`2`
1. [astrandb/sentio](https://github.com/astrandb/sentio) — Custom component for Sentiotec sauna controller ☆`4`
1. [sftgunner/edinplus-integration](https://github.com/sftgunner/edinplus-integration) — eDIN+ Home Assistant Integration ☆`7`
1. [hostcc/hass-gs-alarm](https://github.com/hostcc/hass-gs-alarm) — Custom Home Assistant integration for G90 security systems ☆`7`
1. [dzikus/esphome-xbot](https://github.com/dzikus/esphome-xbot) — ESPHome external component for electric scooters built around ☆`1`
1. [dzikus/esphome-fiido-bms](https://github.com/dzikus/esphome-fiido-bms) — ESPHome component for Fiido ebikes: battery telemetry plus ☆`6`
1. [schwarzenbergf/irtrans](https://github.com/schwarzenbergf/irtrans) — Integration for IRTrans Ethernet devices (LAN DB) ☆`7`
1. [WillCodeForCats/tekmar-482](https://github.com/WillCodeForCats/tekmar-482) — Home Assistant integration for the Tekmar Gateway 482 ☆`11`
1. [jtbgroup/kodi-search-card](https://github.com/jtbgroup/kodi-search-card) — allowing to search in the libraries of kodi ☆`13`
1. [andrewjswan/esphome-components](https://github.com/andrewjswan/esphome-components) — External components for ESPHome ☆`4`
1. [mdvorak/esphome-adaptive-lighting](https://github.com/mdvorak/esphome-adaptive-lighting) — Custom ESPHome Adaptive lighting external component. ☆`11`
1. [v1ack/lelight](https://github.com/v1ack/lelight) — LeLight integration for Home Assistant ☆`11`
1. [sHedC/homeassistant-mastertherm](https://github.com/sHedC/homeassistant-mastertherm) — Mastertherm Component, to communicate and control heat ☆`7`
1. [faeibson/lovelace-multiline-text-input-card](https://github.com/faeibson/lovelace-multiline-text-input-card) — A simple lovelace multiline text input card ☆`15`
1. [safepay/willyweather-forecast-home-assistant](https://github.com/safepay/willyweather-forecast-home-assistant) — WillyWeather forecast for Australia ☆`5`
1. [pcourbin/ecodevices_rt2](https://github.com/pcourbin/ecodevices_rt2) — Home Assistant custom component for GCE Ecodevices RT2 ☆`11`
1. [Danieldiazi/homeassistant-meteogalicia_tides](https://github.com/Danieldiazi/homeassistant-meteogalicia_tides) — integration that provides tides info ☆`4`
1. [RoboMagus/esphome-telnet-server](https://github.com/RoboMagus/esphome-telnet-server) — Telnet server implementation for ESPHome that implements ☆`3`
1. [BenPru/novus300_Rs485](https://github.com/BenPru/novus300_Rs485) — HACS component to control a Paul Novus 300 ventilation system ☆`8`
1. [gheine/esphome-airplay](https://github.com/gheine/esphome-airplay) — ESPHome external component: AirPlay 1 (RAOP) receiver as a media ☆`1`
1. [zacs/ha-polycom_speakerphone](https://github.com/zacs/ha-polycom_speakerphone) — component to monitor Polycom Trio 8800 SIP speakerphones ☆`0`
1. [hectorespert/som-energia-hass](https://github.com/hectorespert/som-energia-hass) — Som Energia for Home Assistant ☆`10`
1. [Skarbo/hass-scinan-thermostat](https://github.com/Skarbo/hass-scinan-thermostat) — Home Assistant integration for Scinan Thermostats ☆`9`
1. [astrandb/viva](https://github.com/astrandb/viva) — modern integration for ViVa weather service from Swedish Sjofartsverket ☆`8`
1. [frimtec/hass-compal-wifi](https://github.com/frimtec/hass-compal-wifi) — component to switch WiFi on/off for Compal CH7465LG modem. ☆`5`
1. [redlukas/emu_mbus_center](https://github.com/redlukas/emu_mbus_center) — Reads Values from a Emu M-Bus Center and exposes them ☆`5`
1. [ErdiTech/erdi-lrf-home-assistant](https://github.com/ErdiTech/erdi-lrf-home-assistant) — ESPHome component + integration for UART laser ☆`0`
1. [3ative/3ative-blue-theme](https://github.com/3ative/3ative-blue-theme) — My Theme 'Blue' - with semi-transparent Cards ☆`8`
1. [9a4gl/hass-centrometal-boiler](https://github.com/9a4gl/hass-centrometal-boiler) — integration for Centrometal Boiler System ☆`13`
1. [basilfx/homeassistant-biketrax](https://github.com/basilfx/homeassistant-biketrax) — PowUnity BikeTrax integration. ☆`9`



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
