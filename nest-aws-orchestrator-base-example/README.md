# 🚀 NestJS AWS Base Starter

Proyecto base ORQUESTADOR en NestJS con integración a:

- ✅ DynamoDB (guardar usuarios)
- ✅ AWS SES (enviar emails reales)
- ✅ Variables de entorno con `.env`

---

## 📦 Instalación

1. Clonar el proyecto:

```bash
git clone <REPO_URL>
cd nestjs-aws-base
```

2. Instalar dependencias:

```bash
npm install
```

3. Crear el archivo `.env` en la raíz del proyecto:

```env
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=TU_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY=TU_SECRET_ACCESS_KEY
SES_SENDER_EMAIL=tu-correo-verificado@tudominio.com
```

> ⚠️ Asegurate de que el correo del campo `SES_SENDER_EMAIL` esté verificado en AWS SES.

4. Crear la tabla en DynamoDB:

- **Nombre**: `users`
- **Clave primaria**: `id` (tipo string)

---

## ▶️ Levantar el servidor

```bash
npm run start:dev
```

---

## 🧪 Probar el endpoint

POST: `http://localhost:3000/register`

Body JSON:

```json
{
  "name": "Ignacio",
  "email": "ignacio@example.com"
}
```

Resultado:

- Guarda el usuario en DynamoDB.
- Envía un email real con SES.
- Muestra logs en consola.

---

## 📁 Estructura del proyecto

```
src/
├── app.module.ts
├── app.controller.ts
├── user/              # Lógica de usuarios y DynamoDB
├── email/             # Envío de emails con SES
├── logger/            # Servicio de logging
├── user-flow/         # Orquestador de flujo de registro
├── db/                # Configuración DynamoDB
```

---

## 🛡️ Roadmap sugerido

- [ ] Validaciones con `class-validator`
- [ ] Manejo de errores global (`HttpExceptionFilter`)
- [ ] Integración con AWS Cognito
- [ ] Tests unitarios (`Jest`)
- [ ] Dockerización

---

## 🧑‍💻 Autor

Ignacio Salas – NestJS + AWS Starter – 2025
