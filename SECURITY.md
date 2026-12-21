# Security & Trust Verification

## Zero Telemetry
Vortex does not transmit analytics, crash dumps, file names, or hardware identifiers to any server.

## Verifying Downloads
Every release published on GitHub Releases includes a `SHA256SUMS.txt` file. Verify locally before running:

```powershell
Get-FileHash .\vortex.exe -Algorithm SHA256
```

## SmartScreen & Code Signing Status
Early beta builds (`v0.1.x`) are currently **unsigned** while evaluating long-term code signing options. Because Windows SmartScreen tracks reputation per signing identity, unsigned binaries trigger a warning dialog on first launch. Always verify `SHA256SUMS.txt` and VirusTotal links on the release page.

## Reporting False Positives
If Windows Defender flags a release build incorrectly, it can be submitted for review via the [Microsoft Security Intelligence file submission portal](https://www.microsoft.com/en-us/wdsi/filesubmission).

## Reporting Security Issues
Please open a private security advisory under the **Security** tab of this repository rather than posting exploit details in a public issue.
