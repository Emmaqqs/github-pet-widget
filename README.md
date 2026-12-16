# GitHub Pet Widget

Una mascota de escritorio para Windows que reúne los pull requests que requieren tu atención. Permanece visible mientras trabajas y consulta GitHub cada tres minutos.

**JavaScript · Electron · Octokit**

## ¿Cuándo vuelvo a revisar un pull request?

Imagina que revisaste una propuesta por la mañana y su autor subió cambios después. El widget compara la revisión con el commit actual y las fechas de actividad para señalar que hay algo nuevo. También distingue las solicitudes de primera revisión, los comentarios en tus propios cambios y los PR de compañeros que elegiste seguir.

| Pregunta | Dónde mirar |
| --- | --- |
| ¿Qué PR aparecen y cómo se clasifican? | [Servicio de GitHub](src/github_service.js) |
| ¿Cuándo se actualiza el widget? | [Proceso principal](src/main.js) |
| ¿Cómo se presenta cada alerta? | [Interfaz](src/renderer.js) |

## Probar la lógica sin conectar una cuenta

Con Git y Node.js instalados, ejecuta estos comandos en PowerShell. La prueba de seguimiento usa respuestas simuladas de GitHub.

```powershell
git clone https://github.com/Emmaqqs/github-pet-widget.git
cd github-pet-widget
node tests/qa_test_watched_teammates.js
```

La prueba comprueba que el widget encuentre y agrupe los PR de compañeros en distintos repositorios.

## Abrir la aplicación

Desde la raíz del proyecto, instala las dependencias y abre Electron.

```powershell
npm ci
npm start
```

La interfaz permite conectar una cuenta de GitHub. Para explorar la lógica puedes quedarte en las pruebas anteriores.

> **Privacidad.** La versión actual guarda el token y un historial de hasta cinco tokens en texto plano en `config.json`, dentro de la carpeta de datos de la aplicación. Evita conectar cuentas sensibles o compartir ese archivo.

> **Automatización opcional.** Mantén Auto-Pilot desactivado si solo quieres recibir avisos. Puede ejecutar pruebas, crear commits y enviar cambios a ramas remotas.

---

## English

GitHub Pet Widget is a Windows desktop companion that checks GitHub every three minutes. It highlights incoming review requests, changes since your last review, feedback on your own pull requests and work from teammates you follow.

Run the Node.js test above to explore the classification logic with simulated GitHub responses. It works without a GitHub account. To launch the interface, run `npm ci` followed by `npm start` from the repository root.

The current version stores up to five tokens in plain text in the application's local `config.json`. Avoid using sensitive accounts or sharing that file. Leave Auto-Pilot off for monitoring only. It can run tests, create commits and push changes to remote branches.
