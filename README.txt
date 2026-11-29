DAPP DE LOTERIA DESCENTRALIZADA - SMART CONTRACTS (UdeA - Blockchain)
=====================================================================
Proyecto academico. NO usar en Mainnet ni con dinero real.
La seleccion del ganador usa datos del bloque (block.prevrandao, timestamp,
number): es pseudoaleatoria y NO es segura para una loteria real.

ARCHIVO
-------
contracts/Loteria.sol  ->  contiene los 3 contratos:
  1. LoteriaToken (ERC-20)  : compra de LOT con ETH (1 LOT = 0.001 ETH). Sin devolucion.
  2. BoletoNFT (ERC-721)    : un NFT por boleto; solo el owner (Loteria) puede mintear.
  3. Loteria                : compra de boletos, premio acumulado, sorteo y pago.

Dependencias: OpenZeppelin Contracts 5.7.0 (importadas desde Remix).
Compilador: Solidity 0.8.20 o superior.

DESPLIEGUE EN SEPOLIA (Remix: Deploy & Run -> Injected Provider - MetaMask)
---------------------------------------------------------------------------
1. Desplegar LoteriaToken.
2. Desplegar BoletoNFT.
3. Desplegar Loteria(direccionToken, direccionNFT).
4. Con la MISMA cuenta que desplegó BoletoNFT: BoletoNFT.transferOwnership(direccionLoteria).
5. Verificar BoletoNFT.owner() == direccionLoteria.
6. Copiar las 3 direcciones en FrontendBlockchain/src/contracts.js.

DIRECCIONES DESPLEGADAS EN SEPOLIA  (completar tras el despliegue)
------------------------------------------------------------------
LoteriaToken : 0x...
BoletoNFT    : 0x...
Loteria      : 0x...

MEJORAS FUNCIONALES DEL EQUIPO
------------------------------
1. Precio de boleto configurable  : setPrecioBoleto(uint) [onlyOwner]. Getter: precioBoletoTokens().
2. Limite acumulado por usuario   : maxBoletosPorUsuario + setMaxBoletosPorUsuario(uint) [onlyOwner];
                                    comprarBoletos revierte con "Excede el maximo de boletos por usuario".
3. Pausar / reanudar ventas       : pausar() / reanudar() [onlyOwner]; con pausa no se compran boletos.
                                    El sorteo SI se puede ejecutar en pausa (pausar = cerrar ventas).
4. Estadisticas                   : totalBoletosVendidos, totalLOTRecaudado.
5. Participantes unicos           : totalParticipantes (+ yaParticipo). Es la mejora que se
                                    muestra en el frontend (src/mejora.js).

SEGURIDAD IMPLEMENTADA
----------------------
- onlyOwner en funciones administrativas y en BoletoNFT.crearBoleto.
- nonReentrant en comprarBoletos y sortearGanador.
- Sorteo de una sola ronda: sorteoRealizado impide pagar dos veces el premio.
- Patron checks-effects-interactions: el estado se actualiza antes de transferir el premio.
- Sorteo imposible sin boletos vendidos.

PRUEBAS FUNCIONALES A EJECUTAR EN REMIX (VM) ANTES DE DESPLEGAR
---------------------------------------------------------------
[ ] comprarTokens con ETH exacto -> balance LOT correcto; con ETH incorrecto -> revierte.
[ ] comprarBoletos sin approve -> revierte "Allowance insuficiente".
[ ] comprarBoletos sin transferOwnership del NFT -> revierte.
[ ] comprarBoletos valido -> NFT emitido, premioAcumulado y totalParticipantes actualizados.
[ ] Segunda compra del mismo usuario -> totalParticipantes sigue igual.
[ ] Superar maxBoletosPorUsuario -> revierte.
[ ] pausar() -> comprarBoletos revierte; reanudar() -> vuelve a funcionar.
[ ] sortearGanador desde cuenta no owner -> revierte.
[ ] sortearGanador sin boletos -> revierte.
[ ] sortearGanador valido -> premio pagado al titular del NFT ganador.
[ ] segundo sortearGanador -> revierte "Sorteo ya realizado".
