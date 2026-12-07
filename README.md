# security-lab

Laboratorio personal de práctica en seguridad web y pentesting ético.
Aquí documento, día a día, lo que voy aprendiendo atacando entornos
deliberadamente vulnerables y construyendo mis propias herramientas.

**Autor:** Braulio Ortiz Castañeda — QFB + Ingeniería en Ciberseguridad
**Contacto:** LinkedIn · correo (ver perfil)

---

## ⚠️ Regla ética

Solo pruebo sistemas que son **míos** o que tienen **autorización explícita**
para practicar (PortSwigger Academy, OWASP Juice Shop, Metasploitable,
TryHackMe). Nunca escaneo ni ataco sistemas de terceros sin permiso por
escrito. Acceder a un sistema sin autorización es delito.

---

## 📂 Estructura

| Carpeta / archivo | Qué contiene |
| --- | --- |
| `writeups/` | Un archivo por reto resuelto: qué era, cómo lo rompí y, sobre todo, **cómo se corrige** |
| `tools/` | Scripts propios (ej. `prediag.py`, pre-diagnóstico pasivo de un sitio) |
| `reports/` | Informes tipo cliente (versiones demo, con datos reales tapados) |
| `bitácora.md` | Registro diario: fecha · qué hice · minutos · una cosa que aprendí |
| `plantilla_writeup.md` | Plantilla base para cada write-up |

---

## 🧰 Herramientas que uso

- **Burp Suite Community** (gratis) — proxy e interceptación
- **nmap, ffuf, whois, gobuster, nikto** — reconocimiento (Linux)
- **sqlmap** — automatización de pruebas de inyección SQL
- **Metasploit Framework** — explotación en laboratorio
- **Docker** — para levantar OWASP Juice Shop
- **Python** — herramientas propias

---

## 📝 Índice de write-ups

1. [SQL injection: retrieval of hidden data](writeups/001-sqli-hidden-data.md)

---

## 📈 Progreso

- PortSwigger Web Security Academy: 1 lab
- OWASP Juice Shop: 0 retos
- Herramientas propias: 0

_(Actualizo estos números cada domingo.)_
