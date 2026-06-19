# 📊 Sales Executive Dashboard

An interactive Excel dashboard for tracking and analyzing sales performance across a team of 136 sales executives spread across multiple regions in India.

## Overview

This workbook provides a consolidated view of individual sales performance against targets, highlighting top performers and those who need support — all in one place.

## File

| File | Description |
|------|-------------|
| `Excel_Dashboard.xlsm` | Macro-enabled Excel workbook with dashboard and raw data |

## Sheets

### DASHBOARD
An interactive summary view showing:
- **Top 5 performers** by total sales
- **Bottom 5 performers** by total sales
- **Top 5 by Target Hit %** — executives closest to or exceeding their target
- **Bottom 5 by Away From Target %** — executives furthest from their target

### RAW DATA
Contains individual records for all 136 sales executives with the following columns:

| Column | Description |
|--------|-------------|
| Emp Code | Unique employee identifier (e.g. `Mum-TCL001`) |
| Sales Executive | Employee name |
| Region | City/region assigned |
| Day 1–5 | Daily sales figures |
| Total Sales | Sum of Day 1–5 |
| Target | Sales target (500 units) |
| Target Hit % | Total Sales ÷ Target |
| Away From Target % | Gap remaining from target |

## Regions Covered

Mumbai · Delhi · Nagpur · Chennai · Pune · Patna · Ranchi · Surat

## How to Use

1. Open `Excel_Dashboard.xlsm` in Microsoft Excel
2. Enable macros if prompted
3. Use the **DASHBOARD** sheet for a quick performance summary
4. Navigate to **RAW DATA** for detailed individual records

## Requirements

- Microsoft Excel 2016 or later (macros required)
- Enable macros on open for full functionality
