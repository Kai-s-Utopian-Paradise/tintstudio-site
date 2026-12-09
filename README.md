# Tint Studio LA

Static website for Tint Studio LA, a Southern California window tinting shop (residential, commercial, and vehicle).

Live site: https://kai-s-utopian-paradise.github.io/tintstudio-site/

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Home and About, with the tint demo background |
| `gallery.html` | Photo gallery of finished jobs |
| `booking.html` | Walk-through and quote request form (also the Contact page) |

Every page shares the same nav: Home, Gallery, Contact, Booking and Scheduling. Contact points to the booking form, since that's where customers reach the shop.

## Images

Photos live in `images/`. `window_tint_demo.jpeg` is the page background. The gallery currently shows `IMG_6715`, `IMG_6716`, and `IMG_7104`. Add more by copying a gallery block in `gallery.html` and pointing it at another file in `images/`.

## Booking form

The form in `booking.html` collects name, email, phone, preferred date and time, address, and notes. It has no backend yet, so submissions aren't delivered anywhere. To make it live, set the form's `action` to a form endpoint or a `mailto:` address for the shop.

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

GitHub Pages publishes the `main` branch automatically.
