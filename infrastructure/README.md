# Despliegue propuesto

Ubuntu + Docker Compose, reverse proxy NGINX y Cloudflare Full Strict, Entra ID. Subdominio y ruta se parametrizan fuera del repositorio público. DB y workers en red privada; no puertos públicos, no privileged ni Docker socket. Piloto 2–4 vCPU y 4–8 GB RAM sujeto a medición. Crear .env.example sin secretos, healthchecks, backup/restore y rollback. No desplegar sin autorización.
