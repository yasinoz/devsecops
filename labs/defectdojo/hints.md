# Lab Hints

**The second scan** is the same two commands you already ran, with two things changed: a different image to scan, and a different output file so you do not overwrite the first report. Build the old Nginx web image from the scanning lab (`labs/scanning/web`) and scan that - it is reliably noisy.

**Importing into the same product** is the key to aggregation. Use `import-scan` again with the *same* `product_name` (`python-app`) but a *new* `engagement_name`. Keep `auto_create_context=true` so the new engagement is created for you. Now one product holds findings from two different images.

**Triaging** happens on a single finding. First find one to triage - the findings endpoint takes filters like `severity=Critical`, and each finding in the JSON has an `id`. Then update that finding with a `PATCH` to `/api/v2/findings/<id>/`. The fields that take it out of the active count are `active` (set to `false`) together with either `false_p` or `risk_accepted` (set to `true`).

After triaging, query the active findings count again - it should be one lower, and re-importing the scan will not bring the finding back.

> Need more? Here's the [solution](solution.md).
