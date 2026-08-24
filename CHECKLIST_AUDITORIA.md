Checklist de Auditoría de Configuración

1.- Auditoría física

* [ ] Los elementos de configuración están identificados.
* [ ] La documentación está versionada.
* [ ] El código fuente está versionado.
* [ ] Las pruebas están versionadas.
* [ ] Existe `.gitignore`.
* [ ] Existe `config/.env.example`.
* [ ] Los archivos sensibles están excluidos mediante `.gitignore`.
* [ ] Existe `CHANGELOG.md`.
* [ ] Existe `CM_STATUS_REGISTER.md`.
* [ ] Existe una plantilla para Pull Requests.

2.- Auditoría funcional

* [ ] Se seleccionó un requisito del sistema.
* [ ] Se definieron tres criterios de aceptación.
* [ ] Se ejecutaron las pruebas.
* [ ] Se registró evidencia de la validación.

3.- Trazabilidad

* [ ] Existe Issue asociado.
* [ ] Existe una rama asociada.
* [ ] Los commits hacen referencia al Issue.
* [ ] Existe Pull Request.
* [ ] El Pull Request fue revisado.
* [ ] El Pull Request fue aprobado.
* [ ] El cambio fue integrado a `main`.

4.- Integridad y Release

* [ ] No existen secretos en el repositorio.
* [ ] La línea base se encuentra en `main`.
* [ ] Se verificaron los cambios antes del Release.
* [ ] Existe un tag de versión.
* [ ] Existe Release Notes.
* [ ] El Release corresponde a una versión aprobada.
