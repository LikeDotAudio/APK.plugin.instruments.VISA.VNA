# Architecture — INSTRUMENT.VNA

← [Manual and Artifacts](INDEX.md)

8 models, 0 command tables, ports 16200 to 16207.

```
INSTRUMENT.VNA/
  thing.json          roles on the bench (authored)
  gui/                VNA.json
  <Model>/            <Model>.gui and <Model>.api.json
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 8720ES, 8753E, E5061B, E5071C, E8361C, N5221B, N5222B, N5245B.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from `_komand/baselines/VNA.json`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
