# JUR: automatiza BIM sin tocar originales

**En el PC Windows de JUR, empieza contando muros en Archicad 28 con la API oficial de Graphisoft y usa T3 Code como interfaz para preparar y revisar scripts.** Claude Desktop sirve para aprender y redactar instrucciones; Claude Code, Codex y OpenCode sirven para trabajar con código. Instala y prueba un asistente a la vez para distinguir los problemas de instalación de los del programa BIM. Después del recuento de muros, prueba una lista de láminas en Revit 2025 y un inventario de capas y cajetines en AutoCAD 2025. Usa únicamente archivos inventados y compara cada salida con un resultado manual conocido. La instalación y los pilotos quedan pendientes en el equipo objetivo; anota lo que ocurra en la [bitácora](BITACORA.md).

## Prepara Windows y comprueba las versiones antes de instalar los asistentes

Usa una sesión de PowerShell con la **cuenta habitual de JUR**, acceso a Internet y las instalaciones licenciadas de Archicad, Revit y AutoCAD. Anota la compilación exacta de cada aplicación desde su diálogo «Acerca de». Cierra los proyectos reales antes de probar scripts y prepara las muestras en una carpeta independiente. WinGet requiere el [Instalador de aplicaciones de Microsoft](https://learn.microsoft.com/es-es/windows/package-manager/winget/); si falta o la empresa bloquea un origen, pide a TI que lo habilite o utiliza la descarga oficial que corresponda. Git versiona los scripts; Node.js LTS aporta npm para Codex y OpenCode; Python 3.12 se reserva para el piloto de Archicad. VS Code es un editor opcional.

**[PC Windows JUR · cuenta habitual de JUR · PowerShell] → lo ejecutas tú:** estos comandos instalan herramientas en tu equipo; la instalación no forma parte de esta entrega. Ejecuta una línea a la vez y detente si falla una dependencia que necesitas.

```powershell
winget --version
winget install --id Git.Git --exact --source winget
winget install --id OpenJS.NodeJS.LTS --exact --source winget
winget install --id Python.Python.3.12 --exact --source winget
# Opcional: editor de código
winget install --id Microsoft.VisualStudioCode --exact --source winget
```

**[PC Windows JUR · cuenta habitual de JUR · PowerShell nuevo] → lo ejecutas tú:** cierra todas las ventanas de terminal y abre otra para comprobar que tu sesión encuentra las herramientas recién instaladas. Si `py` no encuentra 3.12, revisa el lanzador de Python antes de crear el entorno.

```powershell
git --version
node --version
npm.cmd --version
py -3.12 --version
```

## Inicia sesión por separado y usa T3 Code como interfaz de trabajo

**Claude Desktop** es la aplicación de conversación: úsala para pedir explicaciones o revisar un fragmento de código inventado. Ábrela desde Inicio después de instalarla y entra con tu cuenta de Claude. Si Microsoft Store no está disponible, usa la [descarga oficial de Claude](https://claude.com/download) como alternativa al primer comando. **Claude Code** es un producto distinto: requiere un plan de Claude de pago que incluya acceso a Claude Code, o una cuenta de Anthropic Console con facturación configurada; Git para Windows es recomendable, pero opcional para el CLI nativo ([instalación y requisitos de Claude Code](https://code.claude.com/docs/en/setup)). Codex inicia sesión con una cuenta que tenga acceso a Codex; OpenCode requiere elegir y autenticar un proveedor de modelos. Confirma las condiciones de acceso y los costes del proveedor antes de usarlo ([autenticación de Codex](https://developers.openai.com/codex/auth), [proveedores de OpenCode](https://opencode.ai/docs/cli/providers)).

**[PC Windows JUR · cuenta habitual de JUR · PowerShell] → lo ejecutas tú:** instala las aplicaciones en el equipo objetivo, a tu ritmo. Para T3 Code, puedes usar la [descarga estable oficial](https://t3.codes/download) en lugar de WinGet. Para OpenCode elige **V2**, paquete `@opencode/cli`; V1 usa `opencode-ai`. Si ya existe V1, resuélvelo antes de instalar V2 y no mantengas ambos paquetes, porque comparten el comando `opencode` ([instalación de OpenCode](https://opencode.ai/docs/), [Codex CLI](https://developers.openai.com/codex/cli)).

```powershell
winget install --id 9P6K58THS811 --exact --source msstore
winget install --id Anthropic.ClaudeCode --exact --source winget
npm.cmd install -g @openai/codex
npm.cmd install -g @opencode/cli
winget install --id T3Tools.T3Code --exact --source winget
```

**[PC Windows JUR · cuenta habitual de JUR y cuentas propias de proveedor · PowerShell nuevo] → lo ejecutas tú:** verifica las versiones en tu sesión y autoriza cada inicio de sesión en el navegador o terminal con tus propias credenciales. Si PowerShell bloquea los lanzadores `.ps1` instalados por npm, usa `codex.cmd` u `opencode.cmd` en lugar del nombre sin extensión; no necesitas cambiar la política de ejecución. Si falta algún comando, comprueba primero que abriste una terminal nueva.

```powershell
claude --version
codex --version
opencode --version
claude auth login
codex login
opencode auth login
```

**[PC Windows JUR · cuenta habitual de JUR con acceso a Anthropic Console · PowerShell] → lo ejecutas tú:** si prefieres facturación por Console, autentícate con tu propia cuenta mediante esta alternativa a `claude auth login` ([referencia del CLI de Anthropic](https://code.claude.com/docs/en/cli-reference)).

```powershell
claude auth login --console
```

**Elige T3 Code sobre Herdr y Orca para este piloto.** Abre T3 Code desde Inicio, selecciona una carpeta de trabajo que contenga solo código y ejemplos ficticios, y usa un CLI ya autenticado como proveedor. Para la integración con OpenCode, apunta a **V2 2.0.18 o posterior**; el soporte para V1 es limitado. Si T3 no detecta el CLI, ciérralo por completo, vuelve a abrirlo y comprueba primero el CLI en PowerShell. [T3 Code](https://t3.codes/) ofrece una interfaz gráfica para trabajar con agentes; [Herdr](https://herdr.dev/) cobra sentido si necesitas coordinar varias terminales en paneles; [Orca](https://orca.dev/) si necesitas separar cambios en varios árboles de trabajo de Git y revisar código en paralelo. Un piloto con un solo script y una sola persona no necesita esa coordinación. Como primera prueba en T3, pide: «Explícame cómo contar muros de un modelo ficticio. Propón el código y espera mi aprobación antes de ejecutar o cambiar archivos».

## Archicad 28: cuenta muros con la API oficial antes de añadir un puente

Empieza con la **interfaz JSON oficial de Graphisoft** y su paquete Python `archicad==28.3000`; no hace falta un agente de IA ni un complemento para este recuento ([interfaz JSON](https://archicadapi.graphisoft.com/JSONInterfaceDocumentation/), [referencia Archicad 28](https://archicadapi.graphisoft.com/archicadPythonPackage/archicad.releases.ac28.html), [paquete en PyPI](https://pypi.org/project/archicad/28.3000/)). En Archicad 28 crea un `.pln` ficticio con tres muros simples independientes en una sola planta, guarda la muestra fuera del repositorio y selecciona exactamente dos muros. Cierra las demás instancias de Archicad y deja abierta solo la muestra. El recuento esperado se fija antes de ejecutar: **3 muros en la muestra y 2 elementos seleccionados**.

**[PC Windows JUR · cuenta habitual de JUR · PowerShell en la raíz de este repositorio local] → lo ejecutas tú:** crea el entorno Python aislado e instala la versión fijada en el equipo que tiene Archicad 28. No necesitas activar el entorno; si la creación falla, no sigas con la segunda línea.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install 'archicad==28.3000'
```

**[PC Windows JUR · cuenta habitual de JUR · PowerShell en la raíz de este repositorio local] → lo ejecutas tú:** consulta la instancia local abierta en tu sesión y contrasta el resultado con la muestra que preparaste. Pega el bloque completo; imprime información del producto y dos conteos, sin guardar cambios en el modelo.

```powershell
@'
from archicad import ACConnection

try:
    conn = ACConnection.connect()
except ConnectionError as exc:
    raise SystemExit(f'No se pudo conectar a Archicad: {exc}')
if conn is None or conn.version != 28:
    raise SystemExit('Abre solo Archicad 28 con la muestra y vuelve a intentar.')

cmd = conn.commands
print('Producto:', cmd.GetProductInfo())
print('Seleccionados:', len(cmd.GetSelectedElements()))
print('Muros:', len(cmd.GetElementsByType('Wall')))
'@ | .\.venv\Scripts\python.exe -
```

Si la salida difiere, comprueba qué archivo e instancia quedaron abiertos y si la selección de la planta sigue activa. Registra la compilación, la salida observada y el contraste manual. Para inspeccionar un archivo exportado sin mantener Archicad abierto, usa **IFC con IfcOpenShell**; el resultado depende de lo que incluya la exportación. Si el objetivo pasa a ser diseño paramétrico, evalúa aparte el conector **Rhino 8–Grasshopper–Archicad 28** ([IfcOpenShell](https://docs.ifcopenshell.org/), [Graphisoft: conexiones Rhino y Grasshopper](https://www.graphisoft.com/downloads/addons/interoperability/rhino)).

**MCP** es un protocolo para que un asistente invoque herramientas; no se necesita para este piloto. Si la consulta local ya funciona y quieres probar lenguaje natural, los candidatos comunitarios son **Tapir 1.5.9 para AC28 Windows** con [`lgradisar/archicad-mcp`](https://github.com/lgradisar/archicad-mcp) y `ARCHICAD_MCP_MODE=readonly`, o **Tapir 2.0.1** con [`SzamosiMate/tapir-archicad-MCP`](https://github.com/SzamosiMate/tapir-archicad-MCP) ([publicaciones de Tapir](https://github.com/ENZYME-APD/tapir-archicad-automation/releases)). Prueba una combinación por vez y verifica qué comandos expone. El modo `readonly` limita lo que ofrece ese puente; no impone restricciones de lectura o escritura a nivel de Windows. La [beta MCP de Graphisoft](https://www.graphisoft.com/) no aporta evidencia de compatibilidad con AC28 en este informe.

## Revit y AutoCAD 2025: usa primero las herramientas nativas

### Revit: coteja tres números y nombres de lámina

En un `.rvt` sintético crea tres láminas, por ejemplo `JUR-01 Planta`, `JUR-02 Corte` y `JUR-03 Alzado`. Prepara en Dynamo un gráfico `.dyn` que seleccione la categoría de láminas, recupere sus elementos y lea número y nombre sin nodos que escriban parámetros. Marca el nodo que muestra los pares como salida del gráfico. Con la muestra activa, abre **Dynamo Player**, incluido en Revit, selecciona la carpeta local del `.dyn` y ejecuta el gráfico revisado. Compara los tres pares con el Navegador de proyectos; excluye las láminas marcadoras si existen. Si más adelante quieres distribuir un botón propio para la consulta, [pyRevit 5.0.0](https://github.com/pyrevitlabs/pyRevit/releases/tag/v5.0.0.25034%2B1521) declara soporte para Revit 2025 ([Dynamo BIM](https://dynamobim.org/), [ayuda oficial de Revit 2025](https://help.autodesk.com/view/RVT/2025/ESP/)).

El proyecto comunitario [`mcp-servers-for-revit/mcp-servers-for-revit`](https://github.com/mcp-servers-for-revit/mcp-servers-for-revit/releases/tag/v1.0.0) ofrece `Revit2025.zip` en v1.0.0, pero el instalable no se ha verificado contra la compilación de JUR. Para cualquier complemento, comprueba los requisitos de la versión puntual: Revit 2025 original usa **.NET 8** y la documentación de **2025.5** indica **.NET 10**. No uses la etiqueta «2025» como prueba de compatibilidad ni instales un runtime por deducción a partir del nombre del ZIP ([documentación de desarrollo de Autodesk](https://aps.autodesk.com/developer/overview/revit), [ayuda de Revit 2025](https://help.autodesk.com/view/RVT/2025/ENU/)).

### AutoCAD: detecta una capa y un campo de cajetín fuera de norma

En un `.dwg` sintético agrega `JUR-MUROS`, `JUR-COTAS` y una capa de control `PRUEBA-FUERA-DE-NORMA`. Inserta en dos presentaciones un bloque `JUR-CAJETIN` con un atributo `NUM_PLANO`, relleno en una y vacío en la otra. Empieza con **AutoLISP nativo** para inventariar capas y leer las referencias y atributos del cajetín por presentación. La salida debe identificar la capa de control y exactamente un atributo vacío; compara con el Administrador de capas y las propiedades de ambos cajetines. Cuando funcione en la interfaz, puedes reproducir la secuencia con `SCRIPT` y un `.scr` revisado, y luego probar `accoreconsole.exe` para lotes locales sobre muestras desechables. Comprueba que las operaciones que uses funcionan sin interfaz y evita instrucciones de guardado en el piloto ([ayuda de AutoCAD 2025: AutoLISP, scripts y Core Console](https://help.autodesk.com/view/ACD/2025/ENU/)).

No bases el piloto en MCP: [`ACKaraca/AutoCAD_MCP`](https://github.com/ACKaraca/AutoCAD_MCP) no está verificado para AutoCAD 2025 y [`U-C4N/Autocad-MCP`](https://github.com/U-C4N/Autocad-MCP) solo aporta evidencia publicada de ejecución en 2026. Si finalmente necesitas procesar lotes en la nube, evalúa después [Autodesk APS Automation API](https://aps.autodesk.com/developer/overview/automation-api), con archivos cuya transferencia esté autorizada.

## Conclusión: usa discrepancias conocidas para decidir qué ampliar

El resultado útil del piloto es una prueba que detecte sus propios errores: tras comprobar un caso, abre otra muestra sintética con un muro adicional, una lámina renombrada o un cajetín corregido y confirma que cambia solo lo previsto. Si la salida diverge del control manual o no se puede repetir, corrige el script o su alcance antes de usarlo en otras tareas. Guarda en la [bitácora](BITACORA.md) solo versiones, conteos y evidencias que no identifiquen a clientes.

Mantén los archivos de clientes **fuera del repositorio, fuera de las carpetas accesibles a los asistentes y fuera de chats, adjuntos y resultados enviados al proveedor**. Un puente local no convierte en offline a un modelo en la nube: los datos devueltos por el puente pueden viajar al proveedor como contexto. El archivo [`.gitignore`](.gitignore) reduce incorporaciones accidentales a Git, pero no bloquea el acceso de un agente ni la transmisión de datos.
