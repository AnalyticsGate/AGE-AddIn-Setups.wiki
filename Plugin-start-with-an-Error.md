### I get the following error message during installation. How can I fix this?

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/NETRuntimeError.png" alt="AnalyticsGate Reporting">
</p>

This error can be caused by different influences.

### 1. solution approach

Open the Registry Editor and go to the following key.

`HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office`

- In each Office version number, check the subkeys for the "Excel" entry.
- In this Excel key, check if there is an "Options" key in it.
- Check in the Options key if there is a string with the name "OPEN1" in it.
- If yes, delete this entry.

> **Attention:** Do not delete entries with "OPEN", only "OPEN1"!

### 2. solution approach

- The administration has configured stricter ASR rules for MS Office.
- These rules provide more security, but more strongly restrict the use of add-ins.
- To use the add-in, exemptions must be created.
- In the following two screenshots you can see where you can edit the rules.

[ASR-Rules / Link to Microsoft](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/attack-surface-reduction-rules-reference?view=o365-worldwide#asr-rule-to-guid-matrix)

