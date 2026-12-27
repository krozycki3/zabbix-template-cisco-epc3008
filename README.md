# Cisco EPC3008 Zabbix 7.4 Template

This template monitors a Cisco EPC3008 cable modem through its DOCSIS status page.

## Monitored metrics

- Downstream power and SNR for up to 8 channels.
- Upstream transmit power for up to 4 channels.
- Modem operational status and DOCSIS registration stages (including privacy).
- A host dashboard with line charts and signal threshold lines.

## Thresholds

- Downstream power: warning below -10 or above +10 dBmV; critical outside -15 to +15 dBmV.
- Downstream SNR: warning at 33 dB and critical at 30 dB, with conditions that account for channel power.
- Upstream transmit power: warning outside 38 to 48 dBmV.

Thresholds can be adjusted with template macros. The dashboard threshold lines and trigger expressions both use these macros, so changing a macro updates the graphs and alerts together. The signal triggers average over `{$EPC3008.TRIGGER.WINDOW}` (default `5m`).

## Status and availability

- `Cisco EPC3008: Modem is not operational` triggers when DOCSIS registration has not completed.
- `Cisco EPC3008: Status page is not available` triggers when no status page has been received for `{$EPC3008.NODATA}` (default `10m`).
- An unexpected response (for example a login page) makes the download item unsupported instead of storing zeros or missing values. Raw HTML is not kept in history; it is only used to update dependent items.

## Polling interval

The status page is downloaded every 1 minute by default. Change the `{$EPC3008.INTERVAL}` macro on the template or host to use a different interval, for example `30s`. Dependent items are updated whenever the status page is downloaded.

When increasing the polling interval, also adjust `{$EPC3008.TRIGGER.WINDOW}` (keep it at least two polling intervals) and `{$EPC3008.NODATA}` (leave some margin above the polling interval).

## Installation

In Zabbix 7.4, go to **Data collection → Templates → Import**, select the YAML file, and update the existing template. Then link `Template Cisco EPC3008 DOCSIS` to the modem host.

The default `{$EPC3008.URL}` macro points to `http://192.168.100.1/Docsis_system.asp`. Change it if the modem uses a different address.

## Files

- `Template_Cisco_EPC3008_Zabbix_7.4_with_dashboard.yaml` — import file for Zabbix 7.4, including the dashboard.
