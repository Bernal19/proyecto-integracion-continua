# Capturas sugeridas — entrega 3

Lista para el informe y la sustentación. No incluye secretos.

## Jenkins

1. Credencial global con ID `postgres-ci-password` (sin mostrar el valor).
2. Job iniciado por *Started by an SCM change* (Poll SCM).
3. Etapa Build: etiquetas `gestion-productos:<BUILD_NUMBER>` y `gestion-productos-db:<BUILD_NUMBER>`, más SHA corto.
4. Consola de Test: tres pruebas unitarias y la de guardar/consultar producto.
5. `hostname db` resuelto; `salud app=healthy db=healthy`.
6. Pie de consola `Finished: SUCCESS` (sin contraseñas en el log).
7. Historial de builds, incluyendo fallos anteriores (#1–#9) como evidencia de corrección.

## GitHub Actions (alternativa a Codeship)

8. Archivo `.github/workflows/ci.yml`.
9. Último workflow en verde: https://github.com/soft018/proyecto-integracion-continua/actions

## Travis CI y Codeship

10. Archivo `.travis.yml` en el repositorio.
11. Si no hay job real: captura de la limitación (plan de prueba no disponible o petición de tarjeta). No afirmar SUCCESS.
12. Documentación oficial de fin de servicio de Codeship: `docs/codeship-eol.md` y https://docs.cloudbees.com/docs/cloudbees-common/latest/cloudbees-codeship-eol

## Entrega 1 intacta

13. Contenedores `gestion-productos-app` y `gestion-productos-db` en ejecución.
14. `http://localhost:3000/api/salud` respondiendo con host `db`.
