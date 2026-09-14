# SMARD.de
- Official German powergrid operator data
- Link: https://www.smard.de/
- Download Portal: https://www.smard.de/home/downloadcenter/download-marktdaten/
## API
- https://smard.api.bund.dev/
- [Github Documentation](https://github.com/bundesAPI/smard-api)

### Filter
- `resolution` = frequency of observations
  - **quarterhour** or **hour**
- `filter` = category of observations
  - **Power Generation**:
    - `1225` = Wind Offshore
    - `4067` = Wind Onshore
    - `4068` = Solar
  -  **Power Consumption**:
    - `410` = Grid Load (Consumption)
    - `4359` = Residual Load (Consumption)
  - **Official Forecast**
    - `5097` = Forecast Wind + Solar
    - 122 = Total Forecast (should be the same but contains _"other"_ as well ⚠️
- `filtercopy` = must be the same value as `filter`
- `region` = zone of powergrid operation
  - `DE` = Germany
- `regionCopy` = must be the same value as `region`