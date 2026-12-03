# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos | Cristhian Deyson Cahuana Chambi |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

*(Completa esta tabla al final.)*

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | Inyección SQL en login | A03:2021 Injection | Elevation of Privilege | Alta |
| 2 | XSS al buscar en la web | A03:2021 Injection | Tampering | Media |
| 3 | Datos de productos visibles en la API | A01:2021 Broken Access Control | Information Disclosure | Media |
| 4 | Datos y permisos del sistema en Linux | A05:2021 Security Misconfiguration | Information Disclosure | Media |
| 5 | Pruebas en recuperar contraseña | A07:2021 Identification and Authentication Failures | Spoofing | Media |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: 

**Prueba realizada:** 

**Evidencia (lo que observamos):** 

| Elemento | Descripción |
| --- | --- |
| **Condición** |  |
| **Criterio** |  |
| **Causa** |  |
| **Efecto** |  |
| **Recomendación** |  |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° _1_ : _____inyeccion SQL en login__________________

**Prueba realizada:**Inyección SQL en login_Puse ' OR 1=1-- en el correo y 123 en la clave en el login de Juice Shop y tambien probe un script en Python demo_defensa.py 

**Evidencia (lo que observamos):**En el login entro sin clave valida y en demo_defensa.py la consulta armada con texto dejo pasar como admin@juice.pe pero con aumentado la "?" bloqueo el intento.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El campo de ingreso acepta el usuario ' OR 1=1-- y cambia lo que consulta la base de datos |
| **Criterio** | OWASP A03:2021 Injection y usar consultas parametrizadas |
| **Causa** | Juntar lo que escribe el usuario directo en la consulta SQL |
| **Efecto** | Alguien podria entrar a una cuenta sin saber la contraseña real |
| **Recomendación** | Usar consultas parametrizadas como ? y validar bien los campos de entrada |

### Hallazgo N° ___ : _________xss al buscar en la web______________

**Prueba realizada:**Escribi <iframe src="javascript:alert('xss')"> en la barra de búsqueda de Juice Shop.

**Evidencia (lo que observamos):**

| Elemento | Descripción |
| --- | --- |
| **Condición** | El buscador ejecuta el código que puse en vez de tratarlo solo como un texto |
| **Criterio** | OWASP A03:2021 Injection y filtrar o escapar lo que entra por el navegador |
| **Causa** | No limpiar o escapar bien lo que el usuario escribe en la busqueda |
| **Efecto** | Se puede ejecutar codigo en el navegador de quien use la pagina |
| **Recomendación** | Escapar los datos que se muestran en pantalla y configurar una buena CSP. |

### Hallazgo N° _3__ : ___datos de productos visibles en la API_____

**Prueba realizada:**Entre directo en el navegador a la direccion http://localhost:3000/api/products

**Evidencia (lo que observamos):**me devolvio un JSON con toda la lista de productos de precios de imágenes y fechas.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La ruta /api/products me muestra la información de los productos en JSON |
| **Criterio** | OWASP A01:2021 broken access control y revisar permisos de los endpoints |
| **Causa** | falta de control o el filtro deberia ser mas estricto en lo que devuelve la API |
| **Efecto** | se pueden leer datos internos del catalogo de forma rapida |
| **Recomendación** | debe revisar los permisos de cada ruta y devolver solo los datos necesarios |

### Hallazgo N° _4__ : _______datos y permisos del sistema en linux________________

**Prueba realizada:**en la terminal de Ubuntu corri whoami`, `id`, `cat /etc/passwd` y `ls -l /etc/shadow

**Evidencia (lo que observamos):** estoy como deyson (uid=1000) en grupos como sudo y docker y vi la lista de usuarios en /etc/passwd y comprobe que /etc/shadow solo lo lee root (-rw-r-----)

| Elemento | Descripción |
| --- | --- |
| **Condición** | El usuario tiene grupos como sudo y docker y se puede ver la lista de cuentas del sistema |
| **Criterio** | OWASP A05:2021 security misconfiguration y buenas practicas de permisos en Linux |
| **Causa** | tener permisos amplios en la cuenta de trabajo y falta de ajuste fino en el entorno |
| **Efecto** | si alguien entra a la maquina podria intentar escalar permisos usando esos grupos |
| **Recomendación** | dar solo los permisos necesarios y revisar bien quién tiene acceso a sudo o docker |

### Hallazgo N° _5__ : __________pruebas en recuperar contraseña_____________

**Prueba realizada:**Entré a /#/forgot-password con correos como J12934@juice-sh.op o mc.safesearch@juice-sh.op y support@juice-sh.op probando también ' OR 1=1-- en la respuesta

**Evidencia (lo que observamos):**en el formulario pide responder una pregunta de seguridad según el correo que pongas

| Elemento | Descripción |
| --- | --- |
| **Condición** | Recuperar la clave depende de responder la pregunta de seguridad como la pregunta secreta asociada al correo |
| **Criterio** | OWASP A07:2021 Identification and Authentication Failures y recuperacion segura de cuentas |
| **Causa** | usar preguntas de seguridad que a veces son faciles de adivinar |
| **Efecto** | riesgo de que intenten adivinar la respuesta para cambiar la clave de una cuenta |
| **Recomendación** | usar enlaces temporales por correo o codigo de verificación y limitar intentos |

---

## 5. Lista de cotejo (antes de entregar)

- [x] Cada hallazgo describe en texto la prueba y lo que se observó
- [x] Cada hallazgo está clasificado en una categoría OWASP
- [x] Cada hallazgo tiene una recomendación concreta (un control)
- [x] Se completó la tabla resumen con la severidad de cada uno
- [x] Se menciona al menos una implicancia legal (Ley 29733 o 30096)
