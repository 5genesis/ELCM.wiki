## Test-01-01: ELCM Dashboard

| Test Case Name       |ELCM Dashboard| Test Case id                                       |Test-01-01|
|----------------------|------|----------------------------------------------------|---------|
| Test Purpose         | | Verify that the ELCM is running and network reachable| |
| Configuration        | | |         
| Test Tool            | | Web browser | |
| Metric               | | | |
| References           | | | |
| Applicability        | | ELCM | |
| Pre-test conditions  | | The ELCM has been deployed and is listening for connections on a known address. | |
| Test sequence        | Step | Connect to the ELCM address with a web browser   | The ELCM Dashboard should be visible |
|                      | Step | On the `Diagnostics` section, expand the Configuration and Facility logs   | Several validation messages should be visible |
|                      | Step | Review the contents of the logs, ensuring that no unexpected messages appear. If more information is required, remember that the `Debug` messages are hidden by default.  | |
| Test Verdict         | | If no unexpected issues arise, then the ELCM is active and listening for connections | PASS |
| Additional Resources | | | |