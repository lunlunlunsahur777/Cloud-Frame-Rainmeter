# CloudFrame (Rainmeter)

A soft, pastel-pink rounded picture frame Rainmeter widget with a fluffy cloud sitting along the top edge and customizable colors via `settings.ini`.

## Features
- Rounded-corner photo frame with soft drop shadow and overlapping vector cloud
- Auto-cycling slideshow from an image folder (`SlideInterval` in `settings.ini`)
- **Left-click & drag** to move the widget
- **Middle-click** (or **Right-click → Next Photo**) to switch photos

## Installation
1. Copy the `CloudFrame` folder into your Rainmeter skins directory:
   `Documents\Rainmeter\Skins\CloudFrame`
2. Drop your images into `Documents\Rainmeter\Skins\CloudFrame\Images`.
3. Open **Rainmeter**, find **CloudFrame**, and click **Load**.

## Customization (`settings.ini`)
Edit `settings.ini` using `R,G,B,A` values (`0–255`), then **Refresh** the skin in Rainmeter:
- `FrameBorderColor`, `FrameInnerColor`, `FrameShadowColor`
- `CloudFillColor`, `CloudStrokeColor`, `CloudStrokeWidth`, `CloudShadowColor`
- `FrameWidth`, `FrameHeight`, `CornerRadius`, `BorderThickness`
- `ImageFolder`, `SlideInterval`