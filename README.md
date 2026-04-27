# AWS IoT PKI Device Authentication Lab

Proyecto práctico de **PKI, autenticación mutua TLS y comunicación segura de dispositivos IoT en AWS IoT Core**.

El objetivo del laboratorio es simular el aprovisionamiento seguro de dispositivos IoT mediante una autoridad certificadora propia, certificados X.509, políticas de AWS IoT, MQTT sobre TLS y activación automática de certificados mediante un flujo tipo **Just-In-Time Registration (JITR)**.

> Este repositorio está preparado para uso público. No incluye claves privadas, certificados reales, endpoints de AWS, identificadores de cuenta, identificadores de CA ni nombres internos del entorno original.

---

## Objetivos del proyecto

- Crear una **autoridad certificadora propia** para emitir certificados de dispositivo.
- Generar certificados X.509 para autenticar dispositivos IoT.
- Registrar una CA personalizada en **AWS IoT Core**.
- Configurar políticas de acceso para limitar la comunicación MQTT del dispositivo.
- Crear un **Thing Shadow** para representar el estado reportado por el dispositivo.
- Validar la conexión segura mediante **MQTT sobre TLS en el puerto 8883**.
- Automatizar la activación y asociación del certificado mediante **AWS Lambda**, reglas de AWS IoT y eventos de registro de certificados.
- Comprobar la actualización del shadow tras la publicación del dispositivo.

---

## Tecnologías utilizadas

- **AWS IoT Core**
- **AWS Lambda**
- **AWS IAM**
- **MQTT**
- **TLS / mTLS**
- **PKI**
- **Certificados X.509**
- **OpenSSL**
- **Mosquitto clients**
- **Node.js** para la función Lambda
- **Thing Shadows** de AWS IoT

---

## Arquitectura general

```text
┌────────────────────┐
│ Autoridad CA propia│
│  rootCA.pem        │
└─────────┬──────────┘
          │ firma certificados
          ▼
┌────────────────────┐
│ Certificado device │
│ X.509 + clave priv.│
└─────────┬──────────┘
          │ conexión mTLS
          ▼
┌────────────────────┐
│   AWS IoT Core     │
│   MQTT broker TLS  │
└─────────┬──────────┘
          │
          ├── Política IoT
          ├── Thing Shadow
          └── Evento de certificado registrado
                    │
                    ▼
             ┌────────────┐
             │ AWS Lambda │
             │ JITR flow  │
             └────────────┘
```

---

## Flujo de funcionamiento

1. Se crea una **CA raíz propia** usando OpenSSL.
2. Se genera un par de claves para el dispositivo.
3. Se crea un CSR para el dispositivo.
4. La CA firma el certificado del dispositivo.
5. La CA se registra en AWS IoT Core.
6. Se define una política de AWS IoT para controlar las acciones permitidas.
7. Se crea un Thing y su Thing Shadow.
8. El dispositivo intenta conectarse por MQTT sobre TLS usando su certificado.
9. AWS IoT registra el certificado inicialmente en estado pendiente.
10. Una regla de AWS IoT invoca una función Lambda.
11. La Lambda activa el certificado, asocia la política y vincula el certificado al Thing.
12. El dispositivo publica correctamente en el topic del Thing Shadow.
13. Se valida la actualización del estado reportado en AWS IoT Core.

---

## Generación de la CA

Crear la clave privada de la autoridad certificadora:

```bash
openssl genrsa -aes256 -out rootCA.key 4096
```

Crear el certificado público de la CA:

```bash
openssl req -key rootCA.key -new -x509 -days 7300 -out rootCA.pem
```

Esto genera una CA propia con una clave RSA de 4096 bits y un certificado X.509 autofirmado.

---

## Generación del certificado del dispositivo

Crear la clave privada del dispositivo:

```bash
openssl genrsa -out deviceCert_<DEVICE_ID>.key 2048
```

Crear el CSR del dispositivo:

```bash
openssl req -new \
  -key deviceCert_<DEVICE_ID>.key \
  -out deviceCert_<DEVICE_ID>.csr
```

Durante la generación del CSR se puede usar como **Common Name (CN)** el identificador lógico del dispositivo:

```text
Common Name: <DEVICE_ID>
```

Firmar el CSR con la CA:

```bash
openssl x509 -req \
  -in deviceCert_<DEVICE_ID>.csr \
  -CA rootCA.pem \
  -CAkey rootCA.key \
  -CAcreateserial \
  -out deviceCert_<DEVICE_ID>.crt \
  -days 365 \
  -sha256
```

Crear una cadena con el certificado del dispositivo y la CA:

```bash
cat deviceCert_<DEVICE_ID>.crt rootCA.pem > deviceCertAndCACert_<DEVICE_ID>.crt
```

---

## Registro de la CA en AWS IoT Core

En AWS IoT Core se registra el certificado de la CA personalizada en modo **single-account**.

Para demostrar la posesión de la clave privada de la CA, AWS solicita generar un certificado de verificación con un Common Name específico proporcionado durante el proceso de registro.

Ficheros utilizados durante el registro:

```text
rootCA.pem
verificationCert.pem
```

> Los certificados y claves generados durante el laboratorio no deben subirse al repositorio.

---

## Política de AWS IoT

La política de AWS IoT debe limitar las acciones del dispositivo a su propio identificador y a los topics necesarios para interactuar con su Thing Shadow.

Ejemplo orientativo:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iot:Connect"
      ],
      "Resource": [
        "arn:aws:iot:<REGION>:<ACCOUNT_ID>:client/${iot:Connection.Thing.ThingName}"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Publish",
        "iot:Receive"
      ],
      "Resource": [
        "arn:aws:iot:<REGION>:<ACCOUNT_ID>:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Subscribe"
      ],
      "Resource": [
        "arn:aws:iot:<REGION>:<ACCOUNT_ID>:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/*"
      ]
    }
  ]
}
```

En un entorno real conviene aplicar el principio de mínimo privilegio y evitar permisos amplios sobre todos los dispositivos o todos los topics.

---

## Creación del Thing Shadow

Se crea un Thing en AWS IoT Core con un nombre genérico asociado al dispositivo:

```text
iot-device-<DEVICE_ID>
```

El Thing Shadow permite almacenar el estado reportado por el dispositivo y consultarlo desde AWS IoT Core.

Ejemplo de estado reportado:

```json
{
  "state": {
    "reported": {
      "color": {
        "r": 255,
        "g": 255,
        "b": 0
      }
    }
  }
}
```

---

## Primera conexión del dispositivo

La primera conexión se realiza mediante `mosquitto_pub`, usando el certificado del dispositivo, su clave privada y la CA raíz de Amazon correspondiente.

Ejemplo sanitizado:

```bash
mosquitto_pub \
  --cert deviceCertAndCACert_<DEVICE_ID>.crt \
  --key deviceCert_<DEVICE_ID>.key \
  --cafile AmazonRootCA1.pem \
  -h <AWS_IOT_ENDPOINT> \
  -p 8883 \
  -t '$aws/things/iot-device-<DEVICE_ID>/shadow/update' \
  -m '{ "state": { "reported": { "color": { "r": 255, "g": 255, "b": 0 } } } }' \
  -i iot-device-<DEVICE_ID>
```

En este punto, si el certificado todavía no tiene una política asociada ni está activado, la conexión puede fallar. El comportamiento esperado es que AWS IoT detecte el certificado emitido por la CA registrada y lo deje en estado pendiente de activación.

---

## Activación automática con AWS Lambda

Para automatizar el proceso se crea una función Lambda invocada por una regla de AWS IoT.

Responsabilidades de la Lambda:

- Activar el certificado pendiente.
- Asociar la política de AWS IoT al certificado.
- Asociar el certificado al Thing correspondiente.
- Permitir que el dispositivo pueda publicar en su Thing Shadow.

Ejemplo conceptual de acciones realizadas por la Lambda:

```javascript
// Pseudocódigo orientativo
activateCertificate(certificateId);
attachPolicy(policyName, certificateArn);
attachThingPrincipal(thingName, certificateArn);
```

La función necesita un rol de ejecución de IAM con permisos suficientes sobre AWS IoT para modificar certificados, asociar políticas y vincular principals a Things.

---

## Regla de AWS IoT para JITR

La regla se configura para escuchar eventos de certificados registrados por la CA:

```sql
SELECT * FROM '$aws/events/certificates/registered/<CA_CERTIFICATE_ID>'
```

Cuando AWS IoT detecta un certificado emitido por la CA registrada, la regla invoca la Lambda encargada de completar el registro del dispositivo.

---

## Segunda publicación del dispositivo

Una vez activado el certificado y asociada la política, se repite la publicación MQTT:

```bash
mosquitto_pub \
  --cert deviceCertAndCACert_<DEVICE_ID>.crt \
  --key deviceCert_<DEVICE_ID>.key \
  --cafile AmazonRootCA1.pem \
  -h <AWS_IOT_ENDPOINT> \
  -p 8883 \
  -t '$aws/things/iot-device-<DEVICE_ID>/shadow/update' \
  -m '{ "state": { "reported": { "color": { "r": 255, "g": 255, "b": 0 } } } }' \
  -i iot-device-<DEVICE_ID>
```

En esta segunda publicación, el mensaje debería llegar correctamente al topic del Thing Shadow.

---

## Verificación

La correcta ejecución del laboratorio se puede validar revisando:

- El certificado aparece como **ACTIVE** en AWS IoT Core.
- La política de IoT está asociada al certificado.
- El certificado está vinculado al Thing.
- El Thing Shadow contiene el estado reportado.
- El cliente MQTT de prueba de AWS IoT recibe los mensajes publicados.
- La actividad del Thing refleja la comunicación del dispositivo.

---

## Buenas prácticas de seguridad aplicadas

- Uso de autenticación mutua TLS mediante certificados X.509.
- Separación entre CA, certificado de dispositivo y clave privada.
- Registro de CA personalizada en AWS IoT Core.
- Activación controlada de certificados mediante Lambda.
- Uso de Thing Shadows para desacoplar estado del dispositivo.
- Sanitización de endpoints, IDs de cuenta, nombres internos y valores sensibles.
- Exclusión de claves privadas y certificados reales del repositorio.

---

## Ficheros que no deben publicarse

Este tipo de laboratorio genera material sensible. Se recomienda excluir del repositorio:

```gitignore
# Private keys
*.key

# Certificate signing requests
*.csr

# Certificates generated for local testing
*.crt
*.pem
*.srl

# AWS local configuration
.aws/
.env
*.env

# Logs and temporary files
*.log
tmp/
```

> Si se quieren incluir ejemplos, deben utilizarse certificados ficticios, valores placeholder o instrucciones de generación local.

---

## Posible estructura del repositorio

```text
.
├── README.md
├── lambda/
│   └── index.js
├── policies/
│   └── iot-policy.example.json
├── scripts/
│   ├── generate-ca.sh
│   ├── generate-device-cert.sh
│   └── publish-shadow-update.sh
└── .gitignore
```

---

## Competencias demostradas

Este proyecto demuestra conocimientos prácticos en:

- Fundamentos de PKI.
- Creación y firma de certificados X.509.
- Autenticación de dispositivos IoT mediante mTLS.
- Seguridad en comunicaciones MQTT.
- Aprovisionamiento seguro de dispositivos en AWS IoT.
- Gestión de políticas y permisos en AWS.
- Automatización de flujos de registro mediante AWS Lambda.
- Integración entre IoT Core, IAM, Lambda y Thing Shadows.
- Buenas prácticas para preparar un proyecto técnico publicable en GitHub.

---

## Aviso

Este proyecto tiene finalidad formativa y de laboratorio. No debe desplegarse en producción sin revisar previamente:

- Rotación y protección de claves privadas.
- Gestión segura del ciclo de vida de certificados.
- Políticas IAM e IoT con mínimo privilegio.
- Monitorización y auditoría de eventos.
- Revocación de certificados comprometidos.
- Separación de entornos de prueba y producción.
