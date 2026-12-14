# ASSU - Agente de Impresión · Instaladores

Este repositorio solo publica los **instaladores** del agente de impresión térmica de ASSU.
No contiene código.

## Instalar en una caja

1. Instalar primero la ticketera en Windows (no hace falta si es una ticketera de red).
2. Descargar `ASSU-AgenteImpresora-<versión>-instalador.exe` del
   [último release](../../releases/latest) y ejecutarlo (pide administrador).
3. En la ventana que se abre, elegir la ticketera, **Probar impresión** y **Guardar**.

Si ya hay una versión instalada, ejecutar el instalador **encima**, sin desinstalar: así se
conserva la impresora configurada.

## Actualizaciones

Desde la versión 2.3.0 cada caja se actualiza sola: revisa este repositorio cada 6 horas,
verifica la firma digital de la versión y la instala cuando la caja no está imprimiendo.
También se puede forzar desde el ícono del agente, junto al reloj → **Buscar actualizaciones**.

## Archivos de cada release

| Archivo | Para qué |
|---|---|
| `ASSU-AgenteImpresora-<versión>-instalador.exe` | Instalador para Windows 10 y 11 (32 y 64 bits) |
| `version.json` | Lo leen los agentes instalados para saber si hay una versión nueva. Va firmado: si se modifica, los agentes lo rechazan |
