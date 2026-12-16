---
title: "Home Assistant: The Lokal Integrations 🤝"
description: "Integrations built by Malaysians for Malaysians"
date: 2026-05-05 12:00:00 +0800
categories: [Home Assistant]
tags: [homeassistant, smarthome, self-hosting, malaysia, integrations, lokal]
layout: mypost
author: zubirjamal
image: "https://github.com/user-attachments/assets/78c5ef8e-aeb2-4680-a482-d27a436b90dc"
---
# The "Lokal" Advantage: Home Assistant Integrations Built by Malaysians

In my previous post, I talked about why hiring a "pro" for Home Assistant is a mismatch. One of the strongest arguments for the DIY route is the ability to integrate local context.

Standard smart home hubs are built for global markets. They don't know your TNB tariff block, and they certainly don't know when Maghrib is in Kajang. The Malaysian Home Assistant community has filled this gap with custom-built integrations.

Here are some of the most impactful local integrations that turn a "smart house" into a "Malaysian smart home."

### 1. Mastering the "Kita Beli Beras" (Utility & Energy)

Energy and utility monitoring is a hobby for some, but in Malaysia, it's about managing the monthly bill and keeping the household running smoothly.

| Integration | Author | What It Does |
| :--- | :--- | :--- |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[TNB Calculator](https://github.com/salihinsaealal/home-assistant-tnb-calculator)** | Cikgu Salihin | Tracks consumption and applies exact TNB tariff brackets—including NEM Rakyat credits—in real-time |
| <img src="https://raw.githubusercontent.com/danieyal/ha-mytnb/master/custom_components/mytnb/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[myTNB](https://github.com/danieyal/ha-mytnb)** | Latiff Danieyal | Monitors official myTNB electricity accounts: kWh consumption, billing costs, bill history, and daily breakdowns |
| <img src="https://raw.githubusercontent.com/feiming/homeassistant-MyTNB/main/custom_components/mytnb/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[myTNB Smart Meter](https://github.com/feiming/homeassistant-MyTNB)** | Fei Ming | Connects to your TNB smart meter account to pull 30-minute interval energy usage and daily costs |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/main/custom_components/airselangor/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Air Selangor](https://github.com/zubir2k/homeassistant-airselangor)** | Zubir Jamal | Tracks water bills, usage history, balance, payment records, and water disruption notices for Air Selangor accounts |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-paip/main/custom_components/paip/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[PAIP - Air Pahang](https://github.com/zubir2k/homeassistant-paip)** | Zubir Jamal | Monitors Pengurusan Air Pahang Berhad accounts, meter usage, and bills |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-iwk/main/custom_components/iwk/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[IWK - Indah Water](https://github.com/zubir2k/homeassistant-iwk)** | Zubir Jamal | Monitors Indah Water Konsortium sewerage bills, outstanding balance, payment history, and billing PDFs |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-gasrenew/main/custom_components/gas_renew/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Gas Renew](https://github.com/zubir2k/homeassistant-gasrenew)** | Zubir Jamal | Tracks LPG cylinder replenishment dates and estimates remaining days before your cooking gas runs dry |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-spfm/main/custom_components/spfm/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[SPFM - Sunway Property Facility Management](https://github.com/zubir2k/homeassistant-spfm)** | Zubir Jamal | Connects to the SPFM Selfcare portal to track maintenance fees, sinking funds, and billing statements |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-myfuelprice/main/custom_components/myfuelprice/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[MyFuelPrice](https://github.com/zubir2k/homeassistant-myfuelprice)** | Zubir Jamal | Tracks weekly official Malaysian retail fuel prices (RON95, RON97, Diesel) from `data.gov.my` |
| <img src="https://raw.githubusercontent.com/LowKey88/SAJMonitor/main/custom_components/saj_monitor/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[SAJ Monitor](https://github.com/LowKey88/SAJMonitor)** | Hisyam Nasir | Pulls PV generation and battery levels from SAJ Solar Inverters directly into your HA dashboard |

### 2. Automotive, EV & Public Transport (Kereta, Motor & Bas)

Bringing Malaysian transport, EV charging, and commuting convenience right to your smart home.

| Integration | Author | What It Does |
| :--- | :--- | :--- |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[Proton e.MAS](https://github.com/KaiHongTan/proton-emas-home-assistant)** | Kai Hong Tan | Bridges Proton e.MAS telematics for battery SoC, remaining range, charging status, and climate control |
| <img src="https://raw.githubusercontent.com/jimmy93/protonlink-ha/main/custom_components/protonlink/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Proton Link](https://github.com/jimmy93/protonlink-ha)** | Jimmy | Connects Proton vehicles (X50, X70, S70, X90) via Proton Link for status, location, fuel levels, and odometer |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-rapidbus/main/custom_components/prasarana_bus/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Rapid Bus Tracker](https://github.com/zubir2k/homeassistant-rapidbus)** | Zubir Jamal | Live bus positions, route paths, and arrival ETAs for Rapid KL, MRT Feeder, and Rapid Penang via `Data.gov.my` GTFS-RT |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-protrackgps/main/custom_components/protrack_gps/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Protrack GPS](https://github.com/zubir2k/homeassistant-protrackgps)** | Khairul Safwan & Zubir Jamal | Tracks live vehicle/asset locations and status from Protrack 365 GPS trackers inside Home Assistant |

### 3. Climate & Appliances (Sejukkan Rumah & Basuh Baju)

Local hardware and tailored UI cards for typical Malaysian household gear.

| Integration | Author | What It Does |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/doubleukay/godaikin-ha/main/custom_components/godaikin/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Go Daikin](https://github.com/doubleukay/godaikin-ha)** | doubleukay | Integrates Malaysian Daikin air conditioners using the GO DAIKIN app for climate control and energy tracking |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[HaiSmart Laundry Card](https://github.com/kucau0901/haismart-laundry-card/)** | Dr Yusri Salleh | Dedicated Lovelace card for Haier twin washer + dryer laundry centres via `haismart` with cycle timers and controls |

### 4. Spiritual, Health & Lifestyle Integration

A home should reflect the routines and well-being of the people living in it.

| Integration | Author | What It Does |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/main/custom_components/esolattakwim/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[eSolat Takwim](https://github.com/zubir2k/homeassistant-esolattakwim)** | Zubir Jamal | Pulls JAKIM prayer times and Hijri dates for your home zone to automate speakers or lighting |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-esolatgps/main/custom_components/esolatgps/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[eSolat GPS](https://github.com/zubir2k/homeassistant-esolatgps)** | Zubir Jamal | Dynamically calculates JAKIM (and worldwide Aladhan) prayer times from live `person` / `device_tracker` GPS |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-jejakmasjid/main/custom_components/jejakmasjid/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Jejak Masjid](https://github.com/zubir2k/homeassistant-jejakmasjid)** | Zubir Jamal | Discovers nearby masjid, surau, and madrasah for family members & Home zone with distances and bearings |
| <img src="https://raw.githubusercontent.com/mysolat/homeassistant/main/custom_components/solat_my/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[MySolat](https://github.com/mysolat/homeassistant)** | Khairi Adnan | JAKIM prayer time integration with built-in audio selection and volume controls |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-dailyhadith/main/custom_components/daily_hadith/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Daily Hadith](https://github.com/zubir2k/homeassistant-dailyhadith)** | Zubir Jamal | Displays daily authentic hadiths from Sunnah.com (Malay & English) on smart screens or dashboards |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-mutiarahadith/main/custom_components/mutiara_hadith/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Mutiara Hadith](https://github.com/zubir2k/homeassistant-mutiarahadith)** | Zubir Jamal | Delivers daily authentic hadiths and Islamic reflections curated from JAKIM |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-getdoa/main/custom_components/getdoa/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[GetDoa](https://github.com/zubir2k/homeassistant-getdoa)** | Zubir Jamal | Provides bilingual daily Islamic supplications (Doa) for wall dashboards and morning briefings |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-sedekahje/main/custom_components/sedekahje/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Sedekah.je](https://github.com/zubir2k/homeassistant-sedekahje)** | Zubir Jamal | Discovers nearby mosques, suraus, tahfiz, and charity DuitNow QR codes from Sedekah.je with Friday reminders |
| <img src="https://raw.githubusercontent.com/salihinsaealal/wirid-homeassistant/main/custom_components/wirid/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Wirid](https://github.com/salihinsaealal/wirid-homeassistant)** | Cikgu Salihin | Syncs dhikr statistics, daily goals, streaks, and per-waktu totals from the Wirid Android app via webhook |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-caripasarmalam/master/custom_components/caripasarmalam/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Cari Pasar Malam](https://github.com/zubir2k/homeassistant-caripasarmalam)** | Zubir Jamal | Locates nearby night markets across Malaysia by day of the week, GPS location, or Home zone |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-carimakanhalal/main/custom_components/carimakanhalal/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[CariMakanHalal](https://github.com/zubir2k/homeassistant-carimakanhalal)** | Zubir Jamal | Finds JAKIM-certified halal food spots across Malaysia via the CariMakanHalal directory |
| <img src="https://raw.githubusercontent.com/salihinsaealal/intervals-homeassistant/main/custom_components/intervals_icu/icon.png" alt="icon" width="20" align="absmiddle" /> **[Intervals.icu](https://github.com/salihinsaealal/intervals-homeassistant)** | Cikgu Salihin | Pulls endurance fitness and athletic training analytics (fitness load, fatigue, form) from Intervals.icu |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[Xert](https://github.com/salihinsaealal/xert-homeassistant)** | Cikgu Salihin | Brings adaptive training advisor metrics, threshold power, and workout data from Xert into HA |

### 5. AI, Environmental Quality, and Automation

Local environmental data and localized automation give your home actionable context.

| Integration | Author | What It Does |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-malaysiaweather/main/custom_components/malaysia_weather/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Malaysia Weather](https://github.com/zubir2k/homeassistant-malaysiaweather)** | Dr Yusri Salleh & Zubir Jamal | Pulls live observations, regional forecasts, and rain/thunderstorm warnings from MetMalaysia |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-malaysiaairquality/main/custom_components/malaysia_airquality/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Malaysia Air Quality Status (APIMS)](https://github.com/zubir2k/homeassistant-malaysiaairquality)** | Zubir Jamal | Real-time Air Pollutant Index (API / IPU) from DOE Malaysia's APIMS network for air purifier automations |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-arus/main/custom_components/arus/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[ARUS Flood Outlook](https://github.com/zubir2k/homeassistant-arus)** | Zubir Jamal | Malaysian flood risk forecasting, active JKM InfoBencana relief centers (PPS), and METMalaysia warnings with map card |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[Evolution API (WhatsApp)](https://github.com/salihinsaealal/evolution-api-homeassistant)** | Cikgu Salihin & Zubir Jamal | Turns WhatsApp into a first-class notification and interactive messaging channel for HA automations |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[Jarvis Home Assistant](https://github.com/kucau0901/jarvis-home-assistant)** | Dr Yusri Salleh | Streams live Home Assistant state changes and context into Jarvis AI assistants |
| <img src="https://cdn.simpleicons.org/github/6e7681" alt="icon" width="20" align="absmiddle" /> **[HA AI Cost Meter](https://github.com/kucau0901/ha-ai-cost-meter)** | Dr Yusri Salleh | Tracks provider-reported AI token usage and shadow cost metering for LLM integrations in HA |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-platerecognizer/main/custom_components/platerecognizer/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Plate Recognizer](https://github.com/zubir2k/homeassistant-platerecognizer)** | Zubir Jamal | License plate recognition (ALPR/ANPR) from camera snapshots for autogate triggers and visitor logs |

### 6. Hardware Hacks, Dev Utilities & Just for Fun 🧸🛠️

Because smart home automations don't always have to be about electricity bills and utility meters!

| Integration | Author | What It Does |
| :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-furbyconnect/main/custom_components/furby_connect/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Furby Connect](https://github.com/zubir2k/homeassistant-furbyconnect)** | Zubir Jamal | Brings a 2016 Hasbro Furby Connect into HA via BLE to control reactions, sounds, and speech |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-dummytracker/main/custom_components/dummy_tracker/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Dummy Device Tracker](https://github.com/zubir2k/homeassistant-dummytracker)** | Zubir Jamal | Creates virtual `device_tracker` entities with custom GPS coordinates for testing geofencing or pinning locations |
| <img src="https://raw.githubusercontent.com/zubir2k/homeassistant-soranix/main/custom_components/soranix/brand/icon.png" alt="icon" width="20" align="absmiddle" /> **[Soranix](https://github.com/zubir2k/homeassistant-soranix)** | Zubir Jamal | Local `media_player` integration for controlling and monitoring the Soranix desktop music player |

## How to Install These

Most of these are available as Custom Components via the Home Assistant Marketplace. You don't need to be a developer to use them; you just need to be a DIYer who knows how to add a GitHub repository to your setup.

## Join the Community

You don’t have to figure this out alone. The Malaysian Home Assistant community is incredibly active and helpful. Whether you are stuck on a TNB sensor configuration or looking for the best Zigbee smart switches available in local shops, these are the best places to ask:

- Facebook Group: [Home Assistant Malaysia](https://www.facebook.com/groups/homeassistantmalaysia) — Great for seeing others' dashboard inspirations and hardware reviews.
- Telegram Channel: [HASSMalaysia](https://t.me/HAssMalaysia) — Perfect for real-time troubleshooting and quick questions.

## Conclusion: Support Local Devs

These tools exist because local developers spent their personal time building solutions for our community. If you use these, head over to their GitHub repos, give them a Star, and report any bugs you find.
Building a smart home in Malaysia isn't just about buying the right gadgets. It's about using the right "lokal" logic.
