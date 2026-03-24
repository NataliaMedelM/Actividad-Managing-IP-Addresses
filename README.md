# Actividad-Managing-IP-Addresses

# 1. ¿Qué es una dirección IP?

## Concepto

| Tipo | Definición simple                                  | Nivel técnico breve                                                           | Ejemplo                        |
| ---- | -------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------ |
| IP   | Es como la dirección de un dispositivo en internet | Identificador único que permite que los dispositivos se comuniquen en una red | 192.168.1.1                    |
| IPv4 | Tipo antiguo de IP, más corto y común              | Usa 32 bits → máximo ~4.3 mil millones de direcciones                         | 192.168.0.1                    |
| IPv6 | Tipo moderno de IP, mucho más largo                | Usa 128 bits → permite MUCHÍSIMAS más direcciones                             | 2001:0db8:85a3::8a2e:0370:7334 |

---

# ⚙️ 2. Tipos de IP (clave para developers)

## 📌 Diferencias clave

### 🌍 IP pública vs privada

* **Pública**: visible en internet (tu casa en el mapa mundial)
* **Privada**: sólo dentro de tu red (como dentro de tu casa)

### 🔒 IP estática vs dinámica

* **Estática**: nunca cambia
* **Dinámica**: cambia cada cierto tiempo (asignada automáticamente)

## 📊 Tabla resumen

| Tipo     | ¿Qué es?                      | ¿Cuándo se usa?                         | Ejemplo real                           |
| -------- | ----------------------------- | --------------------------------------- | -------------------------------------- |
| Pública  | IP visible en internet        | Servidores, páginas web                 | IP de un servidor en producción        |
| Privada  | IP dentro de tu red local     | Comunicación entre dispositivos locales | 192.168.1.10 (tu laptop)               |
| Estática | IP fija que no cambia         | Backend, servidores, APIs               | API con IP fija                        |
| Dinámica | IP que cambia automáticamente | Usuarios normales (internet en casa)    | Tu router cambia IP cada cierto tiempo |

---

# 💻 3. Conexión directa con desarrollo (CRÍTICO)

## 🧠 ¿Qué IP usa tu backend?

### 🖥️ En local (localhost)

* Usa: `127.0.0.1` o `localhost`
* Solo tu computador puede acceder

### 🌍 En producción

* Usa una IP pública

Ejemplo:

```
http://34.120.55.12:3000
```

---

## ❌ ¿Por qué no puedes acceder a localhost desde otro PC?

Porque:

* `localhost` significa “yo mismo”
* Cada computador tiene su propio `127.0.0.1`

👉 Es como decir: “mi casa” → depende de quién lo diga

---

## ▶️ ¿Qué pasa cuando haces?

```
npm run dev
```

O levantas un servidor en `127.0.0.1`

👉 Ocurre esto:

* Se inicia un servidor (Node, Vite, etc.)
* Se conecta a tu IP local (`127.0.0.1`)
* Escucha en un puerto (ej: 3000)
* Solo tu máquina puede acceder

---

## ☁️ ¿Qué IP usa una base de datos en la nube?

* Usa una IP pública o endpoint DNS

Ejemplo:

```
db-prod.aws.com
```

También puede tener:

* IP privada (si está en red interna cloud)

---

# 🌍 4. Caso práctico real (debugging)

## 🧪 Problema:

“Frontend funciona pero no conecta al backend”

## 🤔 ¿Puede ser problema de IP?

✅ Sí, MUY común

Porque:

* El frontend no sabe dónde está el backend
* IP o URL mal configurada

---

## 🔍 ¿Qué revisar primero?

URL del backend:

```js
fetch("http://localhost:3000/api")
```

* ¿Está corriendo el backend?
* ¿Puerto correcto?
* ¿Es accesible desde esa IP?

---

## 🚨 Errores típicos

* ❌ Usar localhost desde otro dispositivo
* ❌ Puerto incorrecto (3000 vs 5000)
* ❌ Backend en otra IP (192.168.x.x)
* ❌ Firewall bloqueando
* ❌ CORS bloqueando requests

---

# 🧪 5. DHCP y DNS (lo mínimo)

## 📡 ¿Qué hace DHCP?

* Asigna automáticamente una IP a tu dispositivo

## 🌐 ¿Qué hace DNS?

* Traduce nombres a IPs

Ejemplo:

```
google.com → 142.250.190.14
```

---

## 🔄 Flujo: cuando escribes google.com

1. Escribes `google.com`
2. El navegador pregunta a DNS
3. DNS responde con una IP
4. Tu navegador se conecta a esa IP
5. El servidor responde con la web

---

# 🔄 6. Analogía (clave para entender)

* **IP** = dirección de una casa 🏠
* **DNS** = agenda de contactos 📱
* **DHCP** = persona que reparte direcciones automáticamente 🧑‍💼

---

# Guía para tu presentación

## 1. Qué es una IP

👉 Es la dirección de un dispositivo en una red

## 2. Cómo afecta a un developer

* Define cómo se comunican frontend y backend
* Error común: usar mal localhost

Importante en:

* APIs
* despliegues
* bases de datos

## 3. Caso práctico

* Frontend no conecta
* Problema: IP incorrecta
* Solución: revisar URL + puerto + red

## 4. Analogía

👉 Fácil:

* IP = casa
* DNS = agenda
* DHCP = asignador

---

# 🧠 BONUS (nivel pro)

## 🔁 ¿Qué es NAT?

* Traduce IP privada → pública
* Permite que muchos dispositivos usen una sola IP

👉 Ej:

* Toda tu casa usa 1 IP pública

---

## 🐳 ¿Cómo funcionan IPs en Docker?

* Cada contenedor tiene su propia IP interna
* Docker crea una red virtual

Puedes acceder por:

* nombre del servicio (db, api)
* no siempre por IP directa

---

## ☁️ ¿Qué pasa con IP en AWS (EC2)?

Tiene:

* IP pública (internet)
* IP privada (red interna)

La IP pública puede cambiar (si no es elástica)

Puedes usar:

* **Elastic IP → fija**
