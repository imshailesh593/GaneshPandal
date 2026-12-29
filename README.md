<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/banner-night.svg">
  <img src=".github/banner-day.svg" width="100%" alt="Ganeshotsav. Runs a neighbourhood festival, end to end.">
</picture>

# Shakuntal Nagar Ganeshotsav

**A website and admin panel for running a neighbourhood Ganesh festival.** Families book their aarti online, and the organisers manage bookings, prasad sponsors, games and certificates in one place.

The member site is in Marathi and English.

## What it does

**For families**
- Sign in with a mobile number and a one-time code.
- Book an aarti slot from the festival calendar.
- See the festival's public page and photo gallery.

**For organisers**
- Create a festival, and the aarti slots for every day from sthapana to visarjan are made automatically.
- Confirm or cancel bookings, block dates, book for guests and export the list.
- Keep track of mahaprasad sponsors, plots and members.
- Enter game winners by age group and gender, then print PDF certificates.
- Give each admin only the access they need.

## Built with

Laravel 13, PHP 8.3+, Filament 3, Livewire, Tailwind CSS 4, MySQL, Firebase phone sign-in and mPDF.

## Run it

You need PHP 8.3+, Composer, Node.js and a MySQL database.

```bash
git clone https://github.com/imshailesh593/GaneshPandal.git
cd GaneshPandal
cp .env.example .env     # add your database and Firebase details
composer run setup       # installs packages, runs migrations, builds assets
php artisan storage:link
php artisan serve
```

Create the first admin:

```bash
php artisan make:filament-user
php artisan shield:super-admin
```

Phone sign-in needs a Firebase project with Phone authentication turned on. Fill in the `FIREBASE_*` values in `.env`, and keep the service account file outside the repository.

## Project layout

```
app/Filament/    admin screens, exports and winner entry
app/Livewire/    aarti booking board
app/Models/      festivals, slots, bookings, families, games
app/Services/    certificate generator
resources/       pages, certificate templates and fonts
```

---

Built by [Maveric InfoTech](https://mavericinfotech.in).
