# Changelog

## 2026-12-14 - Pest 5

- Dev: Pest 5 (en de Arch- en Laravel-plugin) toegestaan naast 3 en 4. Op PHP 8.4 met Laravel 13 draait CI nu Pest 5 met PHPUnit 13

## 0.2.0 - 2026-12-14

Laravel 11 wordt niet meer ondersteund: vereist nu Laravel 12 of 13 (illuminate/contracts ^12 || ^13). Laravel 11 krijgt geen beveiligingsupdates meer. CI draait PHP 8.3/8.4 tegen Laravel 12 en 13.

## 2026-12-14 - Laravel 11 eruit

- Ondersteuning voor Laravel 11 vervalt (`illuminate/contracts` ^12 || ^13, Testbench 10/11). Laravel 11 krijgt geen beveiligingsupdates meer en Composer weigert die versies in CI
- CI-matrix draait PHP 8.3/8.4 tegen Laravel 12 en 13
- Dependabot bundelt updates per ecosysteem in één PR

## 0.1.1 - 2026-10-28

PHPStan: viewnaam geannoteerd als view-string, geen functionele wijziging.

## 0.1.0 - 2026-10-28

Ondersteuning voor Laravel 12 en 13 (naast 11). Testbench 9/10/11, Pest 3/4, Larastan 3 en PHPStan 2. CI-matrix draait PHP 8.3/8.4 tegen Laravel 11, 12 en 13.

## 2026-10-27 - Laravel 12 en 13

- Ondersteuning voor Laravel 12 en 13 (`illuminate/contracts` ^11 || ^12 || ^13), daarmee ook Livewire 4 via laravel/pulse 1.8
- Dev-tooling bijgewerkt: Testbench 9/10/11, Pest 3/4, Larastan 3 met PHPStan 2
- CI test nu PHP 8.3 en 8.4 tegen Laravel 11, 12 en 13

## 2026-02-04 10:53 - Composer Security Update (Automated)

- Security vulnerabilities opgelost via composer update --with-all-dependencies
- Run composer show --locked voor volledige package lijst
- Composer audit: Geen openstaande kwetsbaarheden meer

All notable changes to `pulse-panphp` will be documented in this file.

## 0.0.1 - 2024-10-18

First release
