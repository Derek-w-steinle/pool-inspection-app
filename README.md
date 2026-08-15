# Pool Inspection Report

A browser-based tool that turns a residential pool inspection into a branded PDF report. Built to replace a paper process at a pool service company.

**Live demo:** https://dereksteinle.com/demo.html

![The inspection form with a sample inspection loaded: job details, water chemistry, and per-item equipment pass, attention, or fail states](docs/screenshot.png)

## What it does

A field tech opens it on a phone at the pool and fills structured inputs: water chemistry, equipment pass or fail, surface condition, and notes. Photos are shot straight into the form, each with its own caption. One tap generates a branded PDF that saves to the device and can go to the customer on the spot. No app to install, no paper to carry.

## Why I built it

Inspections at the company were handwritten on printed sheets with one-word labels and a blank line under each. No photos, no structure, nothing worth handing a customer. I had run the routes myself, so I knew the fields a tech actually needs and the order they work in at a real pool. I built the tool around that, with AI writing the code while I owned every product decision.

## How it works

One HTML file, no backend. Everything runs on the device, so a tech is not waiting on a server while working through an inspection.

- Photo capture and per-photo captions handled in the browser
- PDF built client-side with jsPDF
- Deployed as a static site on Netlify

## A note on origin

This is a clean rebuild made for demonstration. It shares no code with the original internal tool and contains no client branding or customer data.
