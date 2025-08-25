# Amsterdam Fashion Week Google Trends Analysis

This repository contains a Python analysis of global online interest in Amsterdam Fashion Week compared to other major fashion weeks in 2025: Paris, Milan, Copenhagen, and Berlin.

## Fashion Weeks Analyzed

* Milan Fall/Winter 2025/26 Womenswear (Feb 25-Mar 3, 2025)
* Paris Spring/Summer 2026 Menswear (June 24-29, 2025)
* Berlin Spring/Summer 2026 (June 30 - July 3, 2025)
* Copenhagen Spring/Summer 2026 (Aug 4-8, 2025)
* Amsterdam Fashion Week (Aug 30-Sep 4, 2025)

## Data Collection

* Used the `pytrends` library to fetch Google Trends data by topic ID.
* Queried all five topics simultaneously to ensure comparability.
* Examined interest 15 days before each event.

## Data Processing

* Sliced data by 15-day pre-event periods.
* Applied cubic spline interpolation to smooth spiky Google Trends data for better visualization.

## Findings

* Amsterdam has almost no pre-event attention compared to others.
* Paris and Milan dominate online interest.
* Copenhagen and Berlin show moderate-to-low interest.

## Usage

Run the provided Python script to reproduce the analysis and visualizations.
