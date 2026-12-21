# Modbus TCP SCADA Client (dCom)

Predmet: **Akviziciono upravljački sistemi (AUS)**, FTN Novi Sad (PSI / E3).

C# / WPF klijent za komunikaciju sa simuliranim RTU uređajima preko binarnog Modbus TCP protokola.

## Šta je implementirano

- **Modbus TCP funkcije (`Modbus/ModbusFunctions/`):**
  - `ReadCoilsFunction` (FC01) - pakovanje zahteva i parsiranje odgovora
  - `ReadHoldingRegistersFunction` (FC03) - čitanje holding registara
  - `ReadInputRegistersFunction` (FC04) - čitanje ulaznih registara
  - `WriteSingleCoilFunction` (FC05) - upis jednog digitalnog izlaza (`0xFF00` / `0x0000`)
  - `WriteSingleRegisterFunction` (FC06) - upis jednog registra
  - MBAP zaglavlje (`HostToNetworkOrder` / `NetworkToHostOrder`) i detekcija izuzetaka (`FunctionCode + 0x80`).
- **Periodična akvizicija (`ProcessingModule/Acquisitor.cs`):** digitalne tačke na 2 sekunde, analogne na 4 sekunde.
- **Konfiguracija (`dCom/RtuCfg.txt`):** tačke za rezervoarski sistem (`DO_REG`, `IN_REG`, `HR_INT`).
- **WPF interfejs (`dCom/`):** MVVM prikaz stanja i komandi preko `TCPConnection`.

Izvršni fajl simulatora nije uključen u repozitorijum. Za testiranje se koristi lokalni Modbus TCP simulator usklađen sa `dCom/RtuCfg.txt`.

## Struktura rešenja

- `Common/` - interfejsi, enumeracije i pomoćne klase
- `Modbus/` - TCP veza, izvršavanje komandi, parametri i Modbus funkcije
- `ProcessingModule/` - akvizicija, obrada tačaka, alarmi, EGU konverzija
- `dCom/` - WPF aplikacija i `RtuCfg.txt`

## Pokretanje

1. Otvoriti `dCom.sln` u Visual Studio-u (Windows, .NET Framework).
2. Prevesti rešenje (`Debug` ili `Release`).
3. Pokrenuti lokalni Modbus TCP simulator sa parametrima iz `dCom/RtuCfg.txt`, pa pokrenuti `dCom`.

Autor: Mladen Kovačević (PR85/2023)
