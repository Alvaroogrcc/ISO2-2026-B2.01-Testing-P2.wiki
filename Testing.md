# Resultados de testing — P2 (Becas)

Repositorio: https://github.com/Alvaroogrcc/ISO2-2026-B2.01-Testing-P2

Resultados obtenidos con `mvn -B verify` el 2026-12-15 (JDK 27, Maven 3.10.1). Fuentes: `target/surefire-reports/TEST-*.xml` y `target/site/jacoco/jacoco.csv`.

## Informe Surefire

| Suite de pruebas | Tests | Fallos | Errores | Omitidos | Tiempo (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `beca.BecaTest` | 81 | 0 | 0 | 0 | 0,694 |
| **Total** | **81** | **0** | **0** | **0** | **0,694** |

## Informe JaCoCo

| Ámbito | Instrucciones | Ramas | Líneas | Métodos |
| --- | ---: | ---: | ---: | ---: |
| **Global** | **100,00 % (104/104)** | **100,00 % (46/46)** | **100,00 % (15/15)** | **100,00 % (2/2)** |
| `beca.Beca` | 100,00 % (104/104) | 100,00 % (46/46) | 100,00 % (15/15) | 100,00 % (2/2) |

`mvn -B verify` finalizó correctamente con los umbrales configurados de cobertura (líneas y ramas ≥ 80 %).
