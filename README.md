# IFVG – Inversion Fair Value Gap Indicator

## Overview

**IFVG** is a NinjaTrader 8 indicator that detects and visualizes Inversion Fair Value Gaps (IFVG) based on ICT trading concepts.

The indicator automatically identifies bullish and bearish Fair Value Gaps (FVGs) and monitors price movement for inversion. When price closes beyond the opposite boundary of an existing FVG within a configurable number of bars, the indicator identifies the inversion and draws an IFVG box directly on the chart.

It provides a straightforward visual representation of bullish and bearish FVG inversions, with customizable colors, opacity, and historical box management.

<img width="1360" height="686" alt="Capture" src="https://github.com/user-attachments/assets/f9f21c83-35c0-4f22-8237-c4a46f5a671f" />


## Key Features

### 1. Automatic FVG Detection

- Detects bullish Fair Value Gaps.
- Detects bearish Fair Value Gaps.
- Uses a three-candle structure to identify gaps.
- Automatically tracks detected FVGs for potential inversion.

### 2. IFVG Detection

- Identifies bullish IFVGs when price closes above the upper boundary of a bearish FVG.
- Identifies bearish IFVGs when price closes below the lower boundary of a bullish FVG.
- Configurable maximum number of bars allowed for an inversion.
- Automatically removes un-inverted FVGs after the specified period.

### 3. Visual IFVG Boxes

- Draws bullish and bearish inversion zones directly on the price chart.
- Separate colors for bullish and bearish IFVGs.
- Adjustable box opacity.
- Historical IFVG boxes remain visible for reference.

### 4. Historical Management

- Configurable maximum number of visible IFVG boxes.
- Automatically removes the oldest boxes when the maximum is exceeded.
- Helps maintain chart performance and prevents excessive drawing objects.

### 5. Customization

- Adjustable maximum bars to invert.
- Configurable maximum boxes on chart.
- Custom bullish and bearish colors.
- Adjustable box opacity.
- Optional branding text.
- Configurable branding text position and background color.

## Installation

1. Download the ZIP file.
2. Open NinjaTrader 8.
3. Go to **Tools → Import → NinjaScript Add-On**.
4. Select the ZIP file and complete the import.
5. Add **IFVG** from the chart's Indicators menu.

## Usage Guide

1. Add IFVG to your NinjaTrader 8 chart.
2. Configure the maximum number of bars allowed for an FVG inversion.
3. Customize bullish and bearish IFVG colors.
4. Adjust box opacity according to your chart preferences.
5. Set the maximum number of historical boxes displayed.
6. Enable or disable the branding text and choose its position.

## Platform & Requirements

- Platform: NinjaTrader 8
- Indicator: InversionFVG
- Calculation mode: On bar close
- Display: Chart overlay

**Technical Note:** The indicator uses `Calculate.OnBarClose`, meaning FVG detection and inversion confirmation occur on completed bars rather than intrabar tick-by-tick updates. An inversion is confirmed when a candle closes beyond the relevant FVG boundary within the configured maximum number of bars.

## Author

**Nabil Khattabi**

## Disclaimer

This indicator is intended for technical analysis and educational purposes only. It does not provide financial advice or guarantee trading results.

## Copyright

© Nabil Khattabi. All rights reserved.
