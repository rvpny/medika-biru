# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Existing: single-file static HTML/CSS/JS (`index.html`), no build step, no framework. Deployed via Vercel (`.vercel/project.json`). This is one of ~19 portfolio demo landing pages in `C:\laragon\www\porto-dw\`, sibling to real client landing pages built by the same author.

## Users

Primary: families and individuals in Central Jakarta (Jl. Sudirman area) who need a nearby general clinic — routine check-ups, dental, vaccination, lab tests — and want to avoid queueing. Typical scene: mobile phone, deciding within minutes whether to book or call.

## Product Purpose

A clinic landing page that converts a visitor into a booking request (or phone/WA contact). Success = visitor understands in seconds: what this clinic is, why it is trustworthy, how to make an appointment.

## Positioning

Full-family clinic, open every day 07.00–21.00, one-stop services (general + dental + vaccine + lab + child + check-up packages), BPJS & private accepted, online booking without queue.

## Operating Context

Single-page site with anchor navigation (Layanan, Dokter, Booking). Booking form is a demo: `onsubmit` preventDefault + alert confirmation via WhatsApp; no backend. Contact channels: phone, WhatsApp, address, hours. Social links (Instagram, Facebook) point to platform homepages, not real clinic profiles.

## Capabilities and Constraints

- Single `index.html`, inline CSS + minimal vanilla JS (mobile menu toggle). No dependencies beyond Google Fonts.
- Indonesian language throughout.
- Booking form fields: nama, tanggal, jam, dokter/layanan, telepon.
- All content on the current page is authored demo content for a portfolio piece (clinic name, doctors, stats, address are fictional); the redesign must preserve this content and its claims as-is, not invent new ones.
- Static file must keep working when opened directly (`file://`) and on Vercel.

## Brand Commitments

Name: "Klinik Medika Biru" / "Medika Biru". Blue is the incumbent brand color; the redesign replaces the visual world, but the name and the trust facts (hours, BPJS, booking) stay.

## Evidence on Hand

Content inventory lives in the incumbent `index.html`: services list, doctor roster (4 named doctors, "12+" claim), stats (15rb+ pasien, 8 tahun, 4.8★), contact block. No real photos, no real testimonials — future work must not fabricate either; illustrative/demo visuals are allowed if labeled or clearly schematic.

## Product Principles

- Trust beats decoration: proof (hours, BPJS, licensed doctors) leads.
- Booking is the one action; every section serves it.
- Indonesian families, mobile-first, low patience: fast, scannable, no filler.
- Demo honesty: fictional clinic facts stay fictional; nothing invented beyond the inventory above.