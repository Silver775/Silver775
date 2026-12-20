# Alejandro Martínez de León Fabregat

**Desarrollador de software · Python, Java, C++ y COBOL**  
Proyectos de finanzas, banca, pagos y backend con código limpio, pruebas automatizadas e integración continua.

## Sobre mí

Soy Alejandro Martínez de León Fabregat. Desarrollo aplicaciones orientadas al dominio financiero en cuatro lenguajes: Python, Java, C++ y COBOL (GnuCOBOL). Cada portfolio reúne proyectos completos con código fuente, datos de ejemplo ficticios, documentación en español e inglés, pruebas y workflows de GitHub Actions.

Estoy abierto a oportunidades profesionales en desarrollo backend, automatización de procesos, sistemas financieros y pagos.

## Portfolios

| Portfolio | Lenguaje y stack | Aplicaciones |
|---|---|---|
| [COBOL-Finance-Portfolio](https://github.com/Silver775/COBOL-Finance-Portfolio) | GnuCOBOL, Bash, Make, GitHub Actions | 13 aplicaciones batch: `BANKRECON`, `PAYGUARD`, `CLAIMTRACK`, `SEPACHECK`, `INTACCR`, `LOANSCH`, `LIMITMON`, `STLMTNET`, `TAXWITH`, `ARAGING`, `FEEBILL`, `ECLPROV`, `CASHFLOW` |
| [Python-Finance-Portfolio](https://github.com/Silver775/Python-Finance-Portfolio) | Python 3.11+, SQLite, FastAPI, Pydantic v2, pytest, ruff, mypy | 3 aplicaciones: `FINLEDGER`, `HOOKRELAY`, `SPECGUARD` |
| [Java-Finance-Portfolio](https://github.com/Silver775/Java-Finance-Portfolio) | Java 21, Maven, Spring Boot, H2, JUnit 5, JaCoCo, Checkstyle | 2 aplicaciones: `FINROUTE`, `RISKLENS` |
| [Cpp-Finance-Portfolio](https://github.com/Silver775/Cpp-Finance-Portfolio) | C++20, CMake, doctest, nlohmann/json, gcovr | 2 aplicaciones: `FINROUTE`, `RISKLENS` |

## Detalle por portfolio

### COBOL

[**COBOL-Finance-Portfolio**](https://github.com/Silver775/COBOL-Finance-Portfolio) reúne 13 aplicaciones batch con GnuCOBOL que cubren operaciones habituales de banca y pagos:

- `BANKRECON`: conciliación de extractos bancarios con el libro mayor interno.
- `PAYGUARD`: detección de pagos duplicados y reintentos.
- `CLAIMTRACK`: seguimiento de reclamaciones y contracargos.
- `SEPACHECK`: prevalidación de órdenes de pago SEPA.
- `INTACCR`: devengo diario de intereses con convenciones de cómputo de días.
- `LOANSCH`: generación de cuadros de amortización de préstamos.
- `LIMITMON`: seguimiento de límites de crédito y exposición en divisas.
- `STLMTNET`: neteo de obligaciones de pago por contraparte y divisa.
- `TAXWITH`: retenciones fiscales sobre pagos de rentas.
- `ARAGING`: aging de cuentas a cobrar por cliente.
- `FEEBILL`: facturación mensual de comisiones de cuenta.
- `ECLPROV`: provisión de pérdida crediticia esperada por etapa de riesgo.
- `CASHFLOW`: previsión de liquidez y saldo acumulado por cuenta.

Incluye JCL orientativo, documentación bilingüe y un workflow de CI dedicado por aplicación.

### Python

[**Python-Finance-Portfolio**](https://github.com/Silver775/Python-Finance-Portfolio) incluye tres aplicaciones tipadas con layout `src/`, `ruff`, `mypy --strict` y `pytest` con cobertura mínima del 85 %:

- `FINLEDGER`: núcleo contable de partida doble con SQLite, importación idempotente de CSV, informe de rechazos, balance de sumas y saldos y verificación de integridad.
- `HOOKRELAY`: entrega fiable de webhooks con FastAPI y Pydantic v2, `Idempotency-Key`, firmas HMAC-SHA256, reintentos con backoff exponencial y replay de cola muerta.
- `SPECGUARD`: detector de cambios breaking en especificaciones OpenAPI 3.x con resolución de `$ref`/`allOf` e informes en texto, Markdown y JSON.

### Java

[**Java-Finance-Portfolio**](https://github.com/Silver775/Java-Finance-Portfolio) incluye dos aplicaciones Java 21 construidas con Maven, JUnit 5, JaCoCo y Checkstyle:

- `FINROUTE`: motor de enrutamiento de pagos y simulación de comisiones en CLI, con enrutamiento determinista, consumo de capacidad, desempates y informes en texto y JSON.
- `RISKLENS`: servicio REST de decisión de riesgo con Spring Boot 3, motor de scoring de cinco reglas configurable, `Idempotency-Key` con hash SHA-256 y persistencia H2.

### C++

[**Cpp-Finance-Portfolio**](https://github.com/Silver775/Cpp-Finance-Portfolio) incluye dos aplicaciones C++20 construidas con CMake, doctest y gcovr, sin dependencias de red en tiempo de compilación:

- `FINROUTE`: motor de enrutamiento de pagos y comisiones en CLI, con parser CSV RFC 4180 propio, aritmética en unidades mínimas e informes en texto y JSON.
- `RISKLENS`: API REST de decisión de riesgo con servidor HTTP/1.1 propio sobre sockets, SHA-256 propio, almacén JSON local atómico y scoring de cinco reglas configurable.

## Prácticas que verás en los repositorios

- Código organizado por capas y con responsabilidades claras.
- Datos de ejemplo ficticios, nunca datos reales.
- Documentación técnica en español e inglés.
- Scripts de compilación, ejecución y verificación (`build.sh`, `run.sh`, `check.sh`) y `Makefile` por aplicación.
- Pruebas unitarias y de integración con umbrales de cobertura.
- Integración continua con GitHub Actions.
- Sin secretos ni credenciales en el código.

## Nota

Todos los datos de los proyectos son ficticios. Son proyectos de portfolio verificados en local y en GitHub Actions; no son sistemas en producción ni una validación en entornos z/OS.

## Contacto

- LinkedIn: [Alejandro Martínez de León Fabregat](https://www.linkedin.com/in/alejandro-martinez-de-león-fabregat-412623184/)
- GitHub: [Silver775](https://github.com/Silver775)
