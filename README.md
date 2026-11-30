# Taller Piel & Raíz

Sitio web del taller. Es una sola página (`index.html`) con las carpetas `img` y `video`. No necesita instalar nada.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en github.com (puede llamarse `taller-piel-raiz`).
2. Entra al repositorio y elige "Add file" > "Upload files".
3. Arrastra el contenido de esta carpeta: `index.html`, `img`, `video` y este `README.md`. El `index.html` tiene que quedar en la raíz del repositorio, no dentro de otra carpeta.
4. Pulsa "Commit changes".
5. Ve a "Settings" > "Pages". En "Source" elige "Deploy from a branch", la rama `main` y la carpeta `/ (root)`. Guarda.
6. Espera uno o dos minutos. El link aparece en esa misma pantalla y tiene esta forma: `https://TU-USUARIO.github.io/taller-piel-raiz/`

Si cambias algo y lo vuelves a subir, el sitio se actualiza solo en un par de minutos.

## Cuentas y mensajes

- Cualquier persona puede crear una cuenta con su correo desde "Ingresar".
- Para entrar como administrador se usa el usuario `admin` y la contraseña `admin1234`.
- El administrador ve los mensajes con nombre, correo, fecha y hora, y los contesta desde el panel. El usuario ve la respuesta en la página de Contacto, en "Tus mensajes".
- El botón "Responder por correo" abre el programa de correo con la respuesta ya escrita.

## Lo que hay que saber

GitHub Pages solo sirve archivos, no tiene servidor ni base de datos. Por eso las cuentas y los mensajes se guardan en el navegador de cada persona (localStorage). Eso significa dos cosas:

- Un mensaje escrito desde el celular de un cliente no le llega al panel que abres en tu computadora. Cada navegador guarda sus propios datos.
- La contraseña de admin está dentro del código y cualquiera que sepa leerlo la puede ver. Sirve para mostrar y probar el flujo, no para proteger información real.

Para que los mensajes lleguen de verdad desde cualquier dispositivo hace falta conectar un servicio externo (por ejemplo Firebase o Supabase, que tienen plan gratuito). La interfaz ya está lista; habría que cambiar las funciones que leen y guardan los datos (`getMessages`, `saveMessages`, `getUsers`, `saveUsers`) y el inicio de sesión.
