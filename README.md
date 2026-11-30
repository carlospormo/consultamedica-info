# Installing Consulta Médica on the server PC

Step-by-step guide, from the development PC to a working install on the clinic's server PC.
For how the app works on the network, settings and backups in detail, see [README.md](README.md).

## Before you start

- **Development PC:** .NET 10 SDK and Node.js 20.19+ (to build).
- **Server PC:** Windows 10 or 11 and an administrator account. Nothing else needs to be installed.
- **Google Drive backups (optional):** the OAuth client file `client_secret_....json`, downloaded from
  Google Cloud Console → *Google Auth Platform* → **Clientes** → your *Desktop app* client → **Descargar JSON**.
  The app must be published first (status *En producción*). See [Google Cloud setup](#google-cloud-setup-one-time).

## 1. Build the install folder (development PC)

In the repository folder, double-click **`publicar.cmd`**, or run:

```powershell
.\publicar.cmd
```

When it finishes you'll have a **`publish`** folder containing the program, the web pages, `consultamedica.db`
(the data migrated from the old SQL Server app) and `instalar.ps1`.

## 2. Copy it to the server PC

1. Copy the whole `publish` folder to a USB drive, along with the `client_secret_....json` file if you're setting up
   Google Drive.
2. On the server PC, paste it somewhere temporary, for example `C:\Instalar\publish`. The installer copies the
   program to `C:\Program Files\ConsultaMedica` by itself.

If you moved it through a download (email, Drive, a zip) instead of a USB drive, unblock the files first:

```powershell
Get-ChildItem C:\Instalar\publish -Recurse | Unblock-File
```

## 3. Prepare the server PC

1. **Keep it awake:** **Configuración → Sistema → Energía**, set *Suspender* to **Nunca** while plugged in.
2. **Mark the network as private:** **Configuración → Red e Internet → (your Wi-Fi or Ethernet)** → **Red privada**.
   On a public network, the other PCs can't connect.

## 4. Install

1. Open **PowerShell as administrator**: Start menu → type *PowerShell* → right-click → **Ejecutar como administrador**.
2. Go to the folder:
   ```powershell
   cd C:\Instalar\publish
   ```
3. Run the installer.
   - **With Google Drive backups:**
     ```powershell
     powershell -ExecutionPolicy Bypass -File .\instalar.ps1 -GoogleDriveClientSecret "D:\client_secret.json"
     ```
     Use the real path of the JSON. A browser opens: sign in with the backup Google account, click
     **Avanzado → Ir a ConsultaMedica**, then **Continuar / Permitir**.
   - **Local backups only, saved to an external drive:**
     ```powershell
     powershell -ExecutionPolicy Bypass -File .\instalar.ps1 -CarpetaRespaldos "E:\Respaldos ConsultaMedica"
     ```
   - You can combine both options in one command. `-Puerto 8080` changes the port (default 5000).

The installer then:
- copies the program to Program Files;
- copies the old data, but only if this PC has no database yet;
- creates the Windows service, which starts with the PC and needs no one logged in;
- opens the port for the local network only;
- creates a desktop shortcut;
- prints the addresses to use from the other PCs.

You should see **"Consulta Médica está funcionando."** in green, and **"Copiando los datos iniciales…"** among the
messages above it.

## 5. Check that it works (server PC)

1. Open the **Consulta Médica** shortcut on the desktop, or go to `http://localhost:5000`.
2. Search for the cédula of a patient you know: their old consultations should appear.
3. Open `http://localhost:5000/health`:
   - `base de datos` → **Healthy**
   - `respaldo` → **Healthy**, with today's file
   - `google drive` → **Healthy** within a few minutes, with a file name under `ultimo`, and the
     **ConsultaMedica Respaldos** folder appears in the Drive.
4. If you used a JSON file, **delete it** from the USB drive or Downloads folder. A copy is already stored in
   `C:\ProgramData\ConsultaMedica\google-drive`, which only administrators can read.

## 6. Connect the other PCs

1. On each PC, open the address the installer printed, such as `http://SERVER-NAME:5000` or `http://192.168.x.x:5000`.
2. Save it as a favorite, or create a desktop shortcut to it.
3. If the name doesn't work, use the IP address. Then ask whoever manages the router to give the server PC a fixed
   IP (a **DHCP reservation**) so the address never changes.

## Later on

- **Updating the app:** run `publicar.cmd` again on the development PC, copy the new `publish` folder, and run
  `instalar.ps1` again as administrator. Data, settings and the Google Drive connection are kept. The old data is
  **not** copied again, so nothing gets overwritten.
- **Restoring a backup:**
  1. `Stop-Service ConsultaMedica`
  2. Replace `C:\ProgramData\ConsultaMedica\consultamedica.db` with the backup, renamed to `consultamedica.db`.
  3. Delete `consultamedica.db-wal` and `consultamedica.db-shm` if they exist.
  4. `Start-Service ConsultaMedica`
- **Uninstalling:** run `desinstalar.ps1` as administrator. The data in `C:\ProgramData\ConsultaMedica` is kept.

## If something goes wrong

| Problem | Fix |
|---|---|
| "El servicio no respondió" | Look in **Visor de eventos → Registros de Windows → Aplicación**, source *ConsultaMedica*. |
| Other PCs can't connect | Check the network is **Privada**, all PCs are on the same network, and try the IP instead of the name. |
| Old consultations missing | The PC already had a database, so the installer kept it. Check whether `C:\ProgramData\ConsultaMedica\consultamedica.db` existed before you installed. |
| `google drive` shows Degraded | Read the message in `/health`. If it says it's not authorized, run the step 4 command with the JSON again. |

## Google Cloud setup (one time)

Needed only for Google Drive backups. Sign in to <https://console.cloud.google.com> with the Google account that
will hold the backups.

1. **Create a project:** project selector at the top → **Proyecto nuevo** → name `ConsultaMedica` → **Crear**.
2. **Enable the Drive API:** **APIs y servicios → Biblioteca** → search **Google Drive API** → **Habilitar**.
3. **Branding** (*Google Auth Platform* → **Desarrollo de la marca**):
   - **Nombre de la aplicación:** `ConsultaMedica`
   - **Correo electrónico de asistencia del usuario** and **Información de contacto del desarrollador:** your email
   - **Página principal de la aplicación:** `https://<your-user>.github.io/consultamedica-info/`
   - **Vínculo a la Política de Privacidad:** `https://<your-user>.github.io/consultamedica-info/privacidad.html`
   - **Dominios autorizados → + Agregar un dominio:** `<your-user>.github.io`
   - Leave the **logo** empty (a logo requires Google's review) and *Condiciones del Servicio* blank. **Guardar**.

   Google keeps *Publicar app* disabled until the home page and privacy policy links are filled in. Those two pages
   are hosted for free with GitHub Pages: a separate **public** repository `consultamedica-info` with `index.html`
   and `privacidad.html`, and **Settings → Pages → Deploy from a branch → main / (root)**.
   Never use this repository for that: it contains patient records.
4. **Data access** (**Acceso a los datos**): add only the scope `https://www.googleapis.com/auth/drive.file`
   (*Google Drive API*, `.../auth/drive.file`) → **Actualizar** → **Guardar**.
   Don't add `.../auth/drive`: that one gives access to the whole Drive and requires Google's review.
5. **Audience** (**Público**): user type **Externo**. Reload the page and click **Publicar app**; the status must be
   **En producción**. In *Prueba* status Google cancels the access after 7 days and the uploads stop.
6. **Client** (**Clientes → Crear cliente**): type **App de escritorio** → **Crear** → **Descargar JSON**.

When signing in during step 4 of the install, Google warns *"Google no verificó esta app"*: that's expected for
your own app; continue with **Avanzado → Ir a ConsultaMedica**.
