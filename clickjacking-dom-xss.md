# Chained clickjacking and DOM-based XSS in a user feedback form

*Lab exercise from PortSwigger Web Security Academy, December 2026*

## Summary

A user feedback form read a user-supplied value from the URL into the page without encoding it. The field is exposed as a named parameter, so the value could be delivered through the URL, without the victim typing anything. The page also carried no frame-embedding protection, so it could be loaded inside an attacker-controlled page and used as a clickjacking target. Combined, the two issues let an attacker make a logged-in user trigger script in the target origin with a single click.

## What I did

1. Identified the form's input fields and submitted test values.
2. Observed the submitted name value coming back unencoded.
3. Submitted a value containing markup to the name field and confirmed script execution.
4. Noted the field is exposed as a named parameter, so the same value can come from the query string.
5. Confirmed the payload executed through the URL alone, with no form submission.
6. Loaded the page inside an iframe on a separate page and overlaid it, so a click meant for a decoy landed on the target's submit control.

## Root cause

Two independent failures. No frame-embedding restriction, since the response sends neither a CSP frame-ancestors directive nor X-Frame-Options. And unencoded user input reaching a script sink, so markup in the parameter is interpreted as code.

## Impact

An attacker can host a page that frames the target and induces a click. The payload travels in the URL, so the victim types nothing. The script runs in the target origin with the victim's session.

## Remediation

- Send `Content-Security-Policy: frame-ancestors 'none'`, or `X-Frame-Options: DENY` for older clients.
- Apply context-appropriate output encoding at the sink.
- Prefer safe DOM APIs over HTML-parsing sinks.

## Severity

Medium. It needs user interaction and a crafted page, but it ends in script execution in the target origin.

## Evidence

Screenshots from the lab: the clickjacking page, the framed form underneath it, and the result of the click.

![The attack page as the victim sees it: the voucher decoy sits over the real Submit feedback control](images/decoy-overlay.png)

*The attack page as the victim sees it: the voucher decoy sits over the real Submit feedback control.*

![The framed page with the payload already in the Name field](images/payload-in-name-field.png)

*The framed page with the payload already in the Name field, delivered through the URL parameter.*

![After the click, the value written into the page as HTML](images/markup-rendered.png)

*After the click: the value is written into the page as HTML, and the injected img element shows as a broken image.*
