# TICKET-311: Plugin architecture for export formats

**Filed by:** product
**Estimate:** ~6 weeks (two devs)

We currently only export CSV. Next year we might partner with accounting
platforms (Xero, QuickBooks, maybe others), and they'll probably want their own
formats. Let's build a plugin system now so third parties can register their own
exporters without us touching core code: a plugin loader, a versioned exporter
API, a sandbox for third-party code, and a settings page for enabling plugins.

No customer has asked for a new format yet, but it would future-proof us.
