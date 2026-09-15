# SMARD.de
- Official German powergrid operator data
- Link: https://www.smard.de/
- Download Portal: https://www.smard.de/home/downloadcenter/download-marktdaten/

## API
- https://smard.api.bund.dev/
- [Github Documentation](https://github.com/bundesAPI/smard-api)

### Filter for Generation & Consumption
- `resolution` = frequency of observations
  - **quarterhour** or **hour**

- `filter` = category of observations
- `filtercopy` = must be the same value as `filter`

**Power Generation**:
  - `1225` = Wind Offshore
  - `4067` = Wind Onshore
  - `4068` = Solar

**Power Consumption**:
  - `410` = Grid Load (Consumption)
  - `4359` = Residual Load (Consumption)

**Official Forecast**
  - `5097` = Forecast Wind + Solar
  - `411` = Forecast Grid Load (☝️ this filter is not documented in the official doc - we reverse engineered it)
  - `4362` = Forecast Residual Load (☝️ this filter is not documented in the official doc - we reverse engineered it)


**Region**:
- `region` = zone of powergrid operation
  - `DE` = Germany

- `regionCopy` = must be the same value as `region`

> [!IMPORTANT]
> We need to limit the Data to the timerange between `01.01.2022` and `today`

***

# Netztransparenz.de
- Data of the 4 German **T**ransmission **S**ystem **O**perators (**TSOs**)
- We use this for data on _redispatch_ cost in volume
- Link: https://www.netztransparenz.de/de-de/
- Download Page (reBAP): https://www.netztransparenz.de/de-de/Regelenergie/Ausgleichsenergiepreis/reBAP

## API
- ℹ️ **Free** Registration required | [SignUp here](https://api-portal.netztransparenz.de/registration)
- https://api-portal.netztransparenz.de/
- [Swagger UI](https://api-portal.netztransparenz.de/public-swagger-ui)
- [API Documentation](https://api-portal.netztransparenz.de/api-documentation)
- [API Documentation PDF](https://www.netztransparenz.de/cdn/files/21370286-9832-472d-5388-08dedb4f1fc1/dokumentation-webserviceapi-netztransparenz_v1.25.pdf)

⚠️ We need to use **both reBAPs** (deficit and surplus) - the `e` in reBAP stands for "einheitlich" = **uniform**.
The price should be the same, but we need to check this before deciding.

### Filter for reBAP

Description API endpoint | {data} | {product}
-- | -- | --
reBAP deficit / surplus  | nrvsaldo/reBAP | Qualitaetsgesichert

- Group: Data - Balancing capacity
- `datatype`: **reBAP**
- `product`: **Qualitaetsgesichert**
- `dateFrom`: 01.01.2022
- `dateTo`: today / current day

***

# (Optional) Markstammdatenregister MaStR

<img width="800" alt="mastr_detail" src="https://github.com/user-attachments/assets/c747067a-1852-4319-b08d-ec265e5b0c03"/>

- Database for installed powerplant capacity (only necessary if we want to do sidequests on this)
- Link: https://www.marktstammdatenregister.de/MaStR
- Download Portal: https://www.smard.de/home/downloadcenter/download-marktdaten/

## API
- [Public API Endpoints](https://marktstammdaten.api.bund.dev/index.html) Only for single observations
- [SOAP API Endpoint Documentation](https://www.marktstammdatenregister.de/MaStRHilfe/files/webdienst/2026-04-01%20Dokumentation%20MaStR%20Webdienste%20V26.1.pdf) For data collection
