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
    - 1225 = Wind Offshore
    - 4067 = Wind Onshore
  -  **Power Consumption**:
    - 410 = Grid Load (Consumption)
    - 4359 = Residual Load (Consumption)