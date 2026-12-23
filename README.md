# Arquitectura de Solución: Sistema de Banca por Internet BP

Respuesta al ejercicio práctico de arquitectura (modelo C4) para un sistema de banca por internet.

## Entregable

- [Arquitectura-Banca-Internet-BP.pdf](Arquitectura-Banca-Internet-BP.pdf): documento completo.
- Fuente del documento: [docs/arquitectura-banca-internet-bp.md](docs/arquitectura-banca-internet-bp.md) (versión HTML en `docs/`).

## Diagramas

| # | Diagrama | Imagen | Fuente |
|---|---|---|---|
| 1 | Contexto (C4 nivel 1) | [png](diagramas/img/01-contexto.png) | [mmd](diagramas/src/01-contexto.mmd) |
| 2a | Contenedores: canales y entrada (C4 nivel 2) | [png](diagramas/img/02a-contenedores-canales.png) | [mmd](diagramas/src/02a-contenedores-canales.mmd) |
| 2b | Contenedores: servicios, datos y eventos (C4 nivel 2) | [png](diagramas/img/02b-contenedores-servicios.png) | [mmd](diagramas/src/02b-contenedores-servicios.mmd) |
| 3 | Componentes: integración y consultas (C4 nivel 3) | [png](diagramas/img/03-componentes-consultas.png) | [mmd](diagramas/src/03-componentes-consultas.mmd) |
| 4 | Componentes: transacciones, notificaciones y auditoría (C4 nivel 3) | [png](diagramas/img/04-componentes-transacciones.png) | [mmd](diagramas/src/04-componentes-transacciones.mmd) |
| 5 | Componentes: front-end y móvil (C4 nivel 3) | [png](diagramas/img/05-componentes-frontend.png) | [mmd](diagramas/src/05-componentes-frontend.mmd) |
| 6 | Secuencia: autenticación OAuth 2.0 (Authorization Code + PKCE) | [png](diagramas/img/06-secuencia-autenticacion.png) | [mmd](diagramas/src/06-secuencia-autenticacion.mmd) |
| 7 | Secuencia: onboarding con reconocimiento facial | [png](diagramas/img/07-secuencia-onboarding.png) | [mmd](diagramas/src/07-secuencia-onboarding.mmd) |
| 8 | Secuencia: transferencia interbancaria | [png](diagramas/img/08-secuencia-transferencia.png) | [mmd](diagramas/src/08-secuencia-transferencia.mmd) |
| 9 | Infraestructura AWS (HA y DR multirregión) | [png](diagramas/img/09-infraestructura-aws.png) | [mmd](diagramas/src/09-infraestructura-aws.mmd) |

Los diagramas están escritos en [Mermaid](https://mermaid.js.org/) y se pueden editar o volver a generar con `mermaid-cli`.
