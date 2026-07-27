# UpdateBalanceSheet
Script de Python que actualiza los saldos de las cuentas utilizando APIs de varias corredurías de bolsa (Interactive Brokers, Questrade y Wealthsimple Trade).

# Cómo Ejecutar

1. Clona este repositorio.
2. Copia `secrets.example.py` a `secrets.py` y completa tus propias credenciales. `secrets.py` está en el .gitignore, por lo que tus credenciales permanecerán locales. Las variables requeridas para cada correduría se enumeran en las secciones siguientes; los ajustes opcionales (`ENABLE_WEALTHSIMPLE`, `QT_TOKEN_URL`, `QT_REFRESH_TOKEN_PATH`) están documentados en `secrets.example.py`.


### Configuración de la API de Interactive Brokers
1. Establece las siguientes variables de entorno en secrets.py:
- IBKR_TFSA_ACCOUNT_ID
- IBKR_CASH_ACCOUNT_ID
- IBKR_RRSP_ACCOUNT_ID
2. Descarga el [Interactive Brokers Client Portal Gateway](https://download2.interactivebrokers.com/portal/clientportal.gw.zip)
3. Instala Java [Java Download](https://www.java.com/download/ie_manual.jsp)
4. Extrae el archivo clientportal.gw.zip en la raíz del directorio UpdateBalanceSheet.
5. En la raíz del directorio UpdateBalanceSheet, crea un entorno virtual de python venv y actívalo:
```
python -m venv venv
.\venv\Scripts\activate.ps1
pip install -r requirements.txt
```
6. Ejecuta el siguiente comando desde la carpeta clientportal.gw dentro del prompt/terminal de tu elección (CMD, PowerShell):
```
bin\run.bat root\conf.yaml
```
7. Abre https://localhost:5000 para iniciar sesión en tu cuenta de Interactive Brokers y autorizar el proxy del gateway con tus credenciales de cuenta.


### Configuración de la API de Questrade

Questrade utiliza un **token de refresco rotativo**: te autorizas una vez y, en cada ejecución, el script intercambia su token de refresco almacenado por un token de acceso nuevo (y un nuevo token de refresco, que guarda). Esto reutiliza una única autorización de dispositivo en lugar de registrar una nueva en cada ejecución.

1. Ve a la página **My apps** de Questrade y registra una aplicación personal (cualquier URI de redirección funciona, ya que no se utiliza en este flujo).
2. Desde esa aplicación, haz clic en **generate a new token** para obtener un **refresh token**. Haz esto **una sola vez**, ya que cada generación manual crea una nueva autorización de dispositivo.
3. La primera vez que ejecutes el script, se te pedirá que pegues ese token de refresco. Luego se guardará en `qt_refresh_token.txt` (en el .gitignore) y se rotará automáticamente en cada ejecución posterior, sin más solicitudes.

> Si utilizaste anteriormente el flujo interactivo antiguo, puedes eliminar con seguridad las autorizaciones de dispositivo acumuladas desde la página **My apps** de Questrade; este flujo mantiene solo una activa.
>
> Opcional: establece `QT_REFRESH_TOKEN_PATH` en `secrets.py` para almacenar el token en un lugar distinto a la ubicación predeterminada junto a `main.py`.
>
> Cuentas de práctica/sandbox: establece `QT_TOKEN_URL='https://practicelogin.questrade.com/oauth2/token'` en `secrets.py` (el valor predeterminado apunta al host de inicio de sesión real).


### Configuración de la API de Wealthsimple Trade
1. Establece las siguientes variables de entorno en secrets.py.
2. Si utilizas un código 2fa, deberás introducirlo al obtener los datos de la wsimple.api:
- WEALTHSIMPLE_USERNAME
- WEALTHSIMPLE_PASSWORD
- WEALTHIMSPLE_RRSP_ACCOUNT_ID
- WEALTHIMSPLE_TFSA_ACCOUNT_ID

La obtención de datos de Wealthsimple está **activada por defecto**. Si no utilizas Wealthsimple, establece `ENABLE_WEALTHSIMPLE = False` en tu `secrets.py` para omitirlo en esa máquina (no es necesario modificar `main.py` ni mantener una rama separada).

### Configuración de la Hoja de Cálculo

El script escribe los saldos en un libro de Excel **existente**; define su ruta en `secrets.py` (estos son obligatorios; con los valores predeterminados vacíos del ejemplo, la ejecución fallará al intentar abrir el archivo):

- `ACCOUNT_BALANCE_EXCEL_PATH_MACOS` — utilizado en macOS
- `ACCOUNT_BALANCE_EXCEL_PATH_WINDOWS` — utilizado en Windows

El libro debe contener una hoja llamada **`Balances`** con los nombres de las cuentas en la **columna A** (desde la fila 2 hacia abajo) que coincidan con las etiquetas que genera el script; por ejemplo, `QT (TFSA)`, `IBKR (CASH)`, `IBKR (RRSP)`, `WST (TFSA)`. Para cada coincidencia, escribe el saldo, la fecha y la hora en las columnas inmediatamente a la derecha.

- La Columna A es el Account_Name
- La Columna B es el Account_Balance

![image](https://github.com/0xDario/UpdateBalanceSheet/assets/61662791/b3522b87-e75b-45d6-a738-c4b4a288e667)

### Ejecución del script

La forma portátil de ejecutarlo en cualquier SO:

1. Inicia el gateway IB Client Portal e **inicia sesión / autentícalo** (consulta la sección de Interactive Brokers). `main.py` llama a IB inmediatamente sin esperar la autenticación, por lo que el gateway debe estar autenticado *antes* de ejecutar el script, o de lo contrario dará error.
2. Activa tu venv y ejecuta `python main.py`.

En la **primera** ejecución, Questrade te pedirá que pegues un token de refresco (consulta la sección de Questrade anterior); este se guarda en `qt_refresh_token.txt` y se reutiliza automáticamente a partir de entonces.

> El repositorio también incluye los scripts de lanzamiento personales del mantenedor. Estos tienen **rutas locales codificadas** (ubicación del repositorio, nombre de la carpeta del gateway, nombre de usuario de Windows), por lo que debes editarlos para que coincidan con tu propio entorno antes de usarlos:
> - `update_balance_sheet.sh` (macOS): abre el gateway en una nueva terminal, espera a que te autentiques en https://localhost:5001 y luego ejecuta `main.py`.
> - `UpdateBalanceSheet.bat` (Windows): abre el gateway y `main.py` en ventanas separadas. **No** espera a la autenticación, así que asegúrate de que el gateway haya iniciado sesión en https://localhost:5000 antes de que `main.py` llegue a él (lo más sencillo es ejecutar `python main.py` tú mismo una vez que el gateway esté autenticado).
