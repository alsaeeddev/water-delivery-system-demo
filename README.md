# Water Delivery Management System

A web panel for the office and an Android app for the riders of a business that delivers drinking water.
Know where every bottle and every payment is.

![Laravel 13](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Livewire 3](https://img.shields.io/badge/Livewire-3-4E56A6?logo=livewire&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-rider_app-02569B?logo=flutter&logoColor=white)
![Android 8+](https://img.shields.io/badge/Android-8%2B-3DDC84?logo=android&logoColor=white)

<p align="center">
  <a href="https://www.youtube.com/watch?v=sKqiMRB_Moo">
    <img src="images/demo-video.png" alt="Watch the demo video on YouTube" width="860">
  </a>
  <br>
  <em>▶ Click the picture to play the full demo on YouTube</em>
</p>

<p align="center">
  <a href="https://demo.alsaeeddev.com/water"><strong>Try the live demo</strong></a> ·
  <a href="https://www.youtube.com/watch?v=sKqiMRB_Moo"><strong>Watch the video</strong></a> ·
  <a href="https://alsaeeddev.gumroad.com/l/water-delivery-management-system"><strong>Get the source code</strong></a>
</p>

> [!NOTE]
> This page shows the product. The source code is not in this repository: you get the full code of the panel and the
> app [on Gumroad](https://alsaeeddev.gumroad.com/l/water-delivery-management-system).

## What it does

**For the office**

- As many products as you sell, returnable or not, with their own prices and bottle deposits
- The day's stops for every rider, from fixed schedules and phone orders
- Customer accounts with balance, bottles held and security deposit
- Cash, monthly and credit customers, with their own rates
- Evening settlement: the panel works out the cash and bottles each rider must bring back
- Stock of full, empty and damaged bottles
- Reports on sales, dues and their age, rider performance and lost customers; print or Excel
- Manager logins that open only the sections you choose, and an audit log

**For the riders (Android app)**

- The day's stops with address, balance, call, WhatsApp and map buttons
- Bottles given, empties taken and cash in a few taps
- Works without internet and sends the entries later
- Ready-made WhatsApp message after each delivery; the rider presses send

**Easy to run**

- Installer in the browser, no SSH needed
- Customer import from Excel
- Nightly backup, restore and updates from the panel
- Your own currency sign, time zone, date format and country code

## Screenshots

The pictures show made-up data, with "Rs" as the example currency. You change the sign in Settings.

| Dashboard | Today's stops |
|---|---|
| ![Dashboard](images/dashboard.png) | ![Today's stops](images/today.png) |
| **Customer account** | **Rider settlement** |
| ![Customer account](images/customer.png) | ![Rider settlement](images/settlement.png) |
| **Dues and their age** | **Stock** |
| ![Dues report](images/dues.png) | ![Stock](images/stock.png) |

**Rider app**

| Stops of the day | Customer | Delivery |
|---|---|---|
| ![Stops of the day](images/app-today.png) | ![Customer](images/app-customer.png) | ![Delivery](images/app-deliver.png) |

## Try it

Open the [live demo](https://demo.alsaeeddev.com/water). The logins are on its login page. The demo data is made up and
is reset every night.

## What you get

- Full source code of the panel (Laravel 13, Livewire, Tailwind CSS)
- Full source code of the rider app (Flutter), with steps to put your own name, colours and icon on it
- The rider app as a signed APK, ready to install
- Installation and user guide (PDF)
- A license key for up to 3 live sites, your own or your customers'

You pay once and run it on your own hosting, so your data stays with you.

**[Get it on Gumroad →](https://alsaeeddev.gumroad.com/l/water-delivery-management-system)**

## What you need

- Hosting with PHP 8.3 or newer, MySQL or MariaDB, Apache or LiteSpeed, and one cron job. Normal cPanel hosting is enough.
- A domain with https
- Android 8 or newer on the riders' phones

## Good to know

- The panel and the app are in English. The app is for Android only.
- There is no app or login for your customers, and no online card payment.
- You may change the code, but not resell or publish it.

## Questions

Write to [hello@alsaeeddev.com](mailto:hello@alsaeeddev.com).

© 2026 Al Saeed (alsaeeddev). All rights reserved.
