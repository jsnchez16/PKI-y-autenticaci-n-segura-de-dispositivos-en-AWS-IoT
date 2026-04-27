# AWS IoT PKI Device Authentication Lab

Practical project focused on **PKI, mutual TLS authentication, and secure communication for IoT devices in AWS IoT Core**.

The goal of this lab is to simulate secure IoT device provisioning using a custom certificate authority, X.509 certificates, AWS IoT policies, MQTT over TLS, and automated certificate activation through a **Just-In-Time Registration (JITR)** workflow.

> This repository is prepared for public use. It does not include private keys, real certificates, AWS endpoints, account identifiers, CA identifiers, or internal resource names from the original environment.

---

## Project objectives

- Create a **custom certificate authority** to issue device certificates.
- Generate X.509 certificates to authenticate IoT devices.
- Register a custom CA in **AWS IoT Core**.
- Configure AWS IoT policies to restrict device communication.
- Create a **Thing Shadow** to represent the reported state of the device.
- Validate secure communication using **MQTT over TLS on port 8883**.
- Automate certificate activation and association using **AWS Lambda**, AWS IoT rules, and certificate registration events.
- Verify the Thing Shadow update after publishing data from the device.

---

## Technologies used

- **AWS IoT Core**
- **AWS Lambda**
- **AWS IAM**
- **MQTT**
- **TLS / mTLS**
- **PKI**
- **X.509 certificates**
- **OpenSSL**
- **Mosquitto clients**
- **Node.js** for the Lambda function
- **AWS IoT Thing Shadows**

---

## General architecture

```text
┌────────────────────┐
│ Custom root CA     │
│ rootCA.pem         │
└─────────┬──────────┘
          │ signs certificates
          ▼
┌────────────────────┐
│ Device certificate │
│ X.509 + private key│
└─────────┬──────────┘
          │ mTLS connection
          ▼
┌────────────────────┐
│   AWS IoT Core     │
│   MQTT TLS broker  │
└─────────┬──────────┘
          │
          ├── IoT Policy
          ├── Thing Shadow
          └── Certificate registration event
                    │
                    ▼
             ┌────────────┐
             │ AWS Lambda │
             │ JITR flow  │
             └────────────┘
```

---

## Workflow overview

1. A **custom root CA** is created using OpenSSL.
2. A key pair is generated for the device.
3. A CSR is created for the device.
4. The device certificate is signed by the custom CA.
5. The CA is registered in AWS IoT Core.
6. An AWS IoT policy is defined to control the allowed actions.
7. A Thing and its Thing Shadow are created.
8. The device attempts to connect through MQTT over TLS using its certificate.
9. AWS IoT initially registers the certificate in a pending state.
10. An AWS IoT rule invokes a Lambda function.
11. The Lambda function activates the certificate, attaches the policy, and links the certificate to the Thing.
12. The device successfully publishes to the Thing Shadow topic.
13. The reported state update is verified in AWS IoT Core.

---

## CA generation

Create the private key for the certificate authority:

```bash
openssl genrsa -aes256 -out rootCA.key 4096
```

Create the public certificate for the CA:

```bash
openssl req -key rootCA.key -new -x509 -days 7300 -out rootCA.pem
```

This generates a custom CA with a 4096-bit RSA key and a self-signed X.509 certificate.

---

## Device certificate generation

Create the private key for the device:

```bash
openssl genrsa -out deviceCert_<DEVICE_ID>.key 2048
```

Create the device CSR:

```bash
openssl req -new \
  -key deviceCert_<DEVICE_ID>.key \
  -out deviceCert_<DEVICE_ID>.csr
```

During CSR generation, the device logical identifier can be used as the **Common Name (CN)**:

```text
Common Name: <DEVICE_ID>
```

Sign the CSR with the CA:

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

Create a certificate chain containing the device certificate and the CA certificate:

```bash
cat deviceCert_<DEVICE_ID>.crt rootCA.pem > deviceCertAndCACert_<DEVICE_ID>.crt
```

---

## Registering the CA in AWS IoT Core

The custom CA certificate is registered in AWS IoT Core using **single-account** registration mode.

To prove ownership of the CA private key, AWS requests a verification certificate with a specific Common Name provided during the registration process.

Files used during registration:

```text
rootCA.pem
verificationCert.pem
```

> Certificates and keys generated during the lab should not be uploaded to the repository.

---

## AWS IoT policy

The AWS IoT policy should restrict the device actions to its own identifier and to the topics required to interact with its Thing Shadow.

Reference example:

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

In a real environment, the principle of least privilege should be applied, avoiding broad permissions across all devices or topics.

---

## Thing Shadow creation

A Thing is created in AWS IoT Core using a generic name associated with the device:

```text
iot-device-<DEVICE_ID>
```

The Thing Shadow stores the reported state of the device and allows it to be queried from AWS IoT Core.

Example reported state:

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

## First device connection

The first connection is performed with `mosquitto_pub`, using the device certificate, its private key, and the corresponding Amazon root CA.

Sanitized example:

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

At this stage, if the certificate is not active and does not have a policy attached, the connection may fail. The expected behavior is that AWS IoT detects the certificate issued by the registered CA and leaves it in a pending activation state.

---

## Automatic activation with AWS Lambda

To automate the process, a Lambda function is created and invoked by an AWS IoT rule.

Lambda responsibilities:

- Activate the pending certificate.
- Attach the AWS IoT policy to the certificate.
- Associate the certificate with the corresponding Thing.
- Allow the device to publish to its Thing Shadow.

Conceptual example of actions performed by the Lambda function:

```javascript
// Reference pseudocode
activateCertificate(certificateId);
attachPolicy(policyName, certificateArn);
attachThingPrincipal(thingName, certificateArn);
```

The function requires an IAM execution role with enough AWS IoT permissions to update certificates, attach policies, and associate principals with Things.

---

## AWS IoT rule for JITR

The rule listens for certificate registration events issued by the registered CA:

```sql
SELECT * FROM '$aws/events/certificates/registered/<CA_CERTIFICATE_ID>'
```

When AWS IoT detects a certificate issued by the registered CA, the rule invokes the Lambda function that completes the device registration process.

---

## Second device publication

Once the certificate has been activated and the policy has been attached, the MQTT publication is repeated:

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

In this second attempt, the message should be successfully published to the Thing Shadow topic.

---

## Verification

The lab execution can be validated by checking that:

- The certificate appears as **ACTIVE** in AWS IoT Core.
- The IoT policy is attached to the certificate.
- The certificate is associated with the Thing.
- The Thing Shadow contains the reported state.
- The AWS IoT MQTT test client receives the published messages.
- The Thing activity shows communication from the device.

---

## Security best practices applied

- Mutual TLS authentication using X.509 certificates.
- Separation between the CA, the device certificate, and the private key.
- Registration of a custom CA in AWS IoT Core.
- Controlled certificate activation through Lambda.
- Use of Thing Shadows to decouple device state.
- Sanitization of endpoints, account IDs, internal names, and sensitive values.
- Exclusion of private keys and real certificates from the repository.

---

## Files that should not be published

This type of lab generates sensitive material. The following files should be excluded from the repository:

```gitignore
# Private keys
*.key

# Certificate signing requests
*.csr

# Certificates generated for local testing
*.crt
*.pem
*.srl

# Local AWS configuration
.aws/
.env
*.env

# Logs and temporary files
*.log
tmp/
```

> If examples are included, they should use dummy certificates, placeholder values, or local generation instructions.

---

## Suggested repository structure

```text
.
├── README.md
├── README_EN.md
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

## Skills demonstrated

This project demonstrates hands-on knowledge of:

- PKI fundamentals.
- X.509 certificate creation and signing.
- IoT device authentication using mTLS.
- Secure MQTT communication.
- Secure device provisioning in AWS IoT.
- AWS policy and permission management.
- Registration workflow automation with AWS Lambda.
- Integration between IoT Core, IAM, Lambda, and Thing Shadows.
- Good practices for preparing a technical project for a public GitHub repository.

---

## Disclaimer

This project is intended for educational and lab purposes. It should not be deployed to production without reviewing:

- Private key protection and rotation.
- Secure certificate lifecycle management.
- IAM and IoT policies based on least privilege.
- Monitoring and auditing of events.
- Revocation of compromised certificates.
- Separation between test and production environments.
