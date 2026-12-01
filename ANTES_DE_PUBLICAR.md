# Comprobaciones antes de cambiar el repositorio a público

- [ ] Confirmar que se permite publicar el código desarrollado para el TFM, separándolo de los datos empresariales.
- [ ] Mantener fuera del repositorio todos los CSV originales, transformados y resultados exportados.
- [ ] Confirmar que los seis cuadernos publicados tienen `outputs: []` y `execution_count: null`.
- [ ] Revisar todo archivo que se añada posteriormente: el `.gitignore` no impide publicar datos mediante otras vías.
- [ ] Confirmar que ninguna celda contiene credenciales, tokens, contraseñas, direcciones privadas, consultas internas, ejemplos de carreteras individualizadas con sus resultados predictivos ni datos sensibles incrustados en texto/código.
- [ ] Verificar que todas las rutas de Google Drive utilizan `MyDrive/TFM_Alava/` y que no se han añadido rutas locales personales.
- [ ] Abrir varios cuadernos desde GitHub para comprobar que el código y el Markdown se visualizan correctamente.
- [ ] Si se publican figuras o ejemplos más adelante, comprobar que no proceden de datos privados.
- [ ] Pegar la URL definitiva del repositorio en el Anexo A del TFM.

**Advertencia:** Git conserva el historial de los commits. Si se sube accidentalmente información sensible, borrarla en un commit posterior no garantiza su eliminación del historial ni de copias externas.
