# Firmware do ESP32 (trabalho futuro)

Ainda não há código aqui. Hoje a telemetria legítima vem do publisher simulado
(`scripts/mock-sensor.py`, serviço `mock-sensor` do Docker Compose).

O plano é um firmware que publique temperatura e umidade a cada 2 s, no lugar do
publisher simulado. O fluxo está em
[docs/specs/track-a-confidentiality-integrity.md](../../../docs/specs/track-a-confidentiality-integrity.md).
