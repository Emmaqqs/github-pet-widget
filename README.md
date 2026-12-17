# GitHub Pet Widget

**Ya revisé este pull request por la mañana. ¿Tengo que volver a abrirlo?**

Esta mascota vive en el escritorio de Windows y revisa GitHub cada tres minutos. Si llega una solicitud de revisión, alguien comenta en un cambio tuyo o hay actividad después de tu última revisión, el widget te avisa sin que tengas que recorrer cada repositorio.

## Qué cuenta como novedad

Imagina que revisaste el commit `a1` y el autor acaba de subir `b2`. El [servicio de GitHub](src/github_service.js) puede comparar el identificador asociado a tu revisión con el de la rama actual. También compara cuándo participaste por última vez con la actividad posterior del hilo. Por eso puede aparecer una alerta aunque el código siga igual.

| Situación | Qué consulta el widget |
| --- | --- |
| Te piden una primera revisión | Solicitudes pendientes y tu participación previa |
| Ya revisaste el PR | Commit revisado, commit actual y actividad posterior |
| El PR es tuyo | Intervenciones de otras personas después de la tuya |
| Sigues a alguien del equipo | Autor y repositorio que elegiste seguir |

La separación entre [Octokit y la clasificación](src/github_service.js), [el proceso principal de Electron](src/main.js) y [la interfaz](src/renderer.js) permite probar las reglas sin abrir una ventana ni conectar una cuenta.

## Probarlo sin iniciar sesión

Desde la carpeta del proyecto, con Node.js instalado, ejecuta esta prueba.

```sh
node tests/qa_test_watched_teammates.js
```

La [prueba](tests/qa_test_watched_teammates.js) usa respuestas simuladas de GitHub y comprueba cómo se agrupan los PR de compañeros en distintos repositorios.

## Abrir la mascota en Windows

```sh
npm ci
npm start
```

**Antes de conectar tu cuenta**, ten en cuenta que esta versión guarda el token y un historial de hasta cinco tokens en texto plano en `config.json`, dentro de la carpeta de datos de la aplicación. Evita usar cuentas sensibles o compartir ese archivo.

**Para recibir solo avisos**, deja Auto-Pilot desactivado. La automatización opcional puede ejecutar pruebas, crear commits y enviar cambios a ramas remotas.

<details>
<summary>English overview</summary>

A Windows desktop pet that checks GitHub every three minutes. It compares the commit you reviewed with the current head and looks for later activity on the thread. It also tracks incoming review requests, feedback on your own PRs and teammates you choose to follow.

Run `node tests/qa_test_watched_teammates.js` to try the tracking logic with simulated responses. The app stores tokens in plain text in its local `config.json`, including a history of up to five tokens. Avoid sensitive accounts. Leave Auto-Pilot off for monitoring only, as it can run tests, commit and push changes.

</details>
