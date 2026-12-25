---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.2"
---

# Alert history uses different platform and project scopes or lacks a project real-time view on ACP

## Issue

The same alert data appears different in the platform and project pages:

- **Operations Center > Alerts > Real-time Alerts** can show business alerts when the data source is set to **Business**.
- **Operations Center > Alerts > Alert History** shows platform history by default and does not show project history in that default view.
- **Project > Observability > Alert History** shows project history, including alerts that are still firing, but the project area has no separate real-time alert view.

This is a difference in page scope and query behavior, not necessarily a missing alert.

## Root Cause

### Cause 1: the two history pages use different default data sources

Operations Center alert history defaults to the **Platform** source. Project Observability alert history defaults to the **Business** source. Therefore, an alert can be present in project history while it is absent from the default Operations Center history query.

### Cause 2: project alert history does not exclude firing records by default

Project alert history queries alert event or notification records without excluding the `Firing` status. A record that is still firing can therefore appear in the history page. The page is showing an alert record, not only alerts that have already been resolved.

### Cause 3: the project page has no real-time alert view

The project alert page queries alert histories and does not provide a project-scoped real-time alert page. Real-time alerts are available from the platform alert view, where the data source can be selected.

## Resolution

### Cause 1: the two history pages use different default data sources

1. To review project alerts from the platform view, open **Operations Center > Alerts > Real-time Alerts** and set **Data Source** to **Business**.
2. To review project history, use **Project > Observability > Alert History**. Do not use the default Operations Center history result as a complete list of project alert history.
3. When comparing the pages, compare records with the same source: **Platform** with **Platform**, or **Business** with **Business**.

### Cause 2: project alert history does not exclude firing records by default

1. Treat a record with status `Firing` as an active alert, even when it is listed on the history page.
2. Use the alert status to distinguish `Firing` from `Resolved`. A history entry is not proof that the alert has ended.
3. If a page or report must contain only completed alerts, filter for `Resolved` when that filter is available. The default project history query does not perform this exclusion.

### Cause 3: the project page has no real-time alert view

1. Use **Operations Center > Alerts > Real-time Alerts** for the platform's real-time alert view.
2. Set the data source to **Business** to inspect business alerts.
3. Use **Project > Observability > Alert History** for project-scoped records. The project page does not currently provide a separate real-time/history switch.

## Diagnostic Steps

1. Open **Operations Center > Alerts > Alert History** and record its selected source. Expected: the default source is **Platform**.
2. Open **Project > Observability > Alert History** and compare the same time range. Expected: the default source is **Business**, and project records can be present even when the Operations Center default view has none.
3. Inspect the status of a record shown in the project history. Expected: a record with status `Firing` is still active; a record with status `Resolved` has ended.
4. Open **Operations Center > Alerts > Real-time Alerts** and select **Business** as the data source. Expected: current business alerts are visible there. The project Observability area has no equivalent real-time page.
