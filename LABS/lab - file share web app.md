# ShareSafely: Azure File-Sharing Web Application

> **Project:** Time-limited file sharing with Azure Blob Storage  
> **Stack:** Ubuntu VM · Node.js · Express · Azure Storage · Azure Key Vault · Cloudflare DNS  
> **Region:** `eastus`  
> **Lab hostname:** `sharesafely.cyriltest.site`

## Project Overview

**Objective:** Build a simple web application that uploads files to a private Azure Blob container and generates a **read-only, one-hour Shared Access Signature (SAS) URL** for downloading them.

**Request flow:** Browser → Cloudflare DNS → Azure VM → Node.js upload handler → Azure Blob Storage → SAS download URL

### What This Lab Demonstrates

- Azure resource provisioning with PowerShell
- Blob storage and private containers
- Key Vault secret storage concepts
- Linux VM setup and Node.js application hosting
- HTML forms and file uploads
- SAS token generation and expiration
- NSG rules and Cloudflare DNS



---

## 1. Create the Resource Group

Open Azure Cloud Shell in **PowerShell** and run:

```powershell
New-AzResourceGroup -Name sharesafely-rg -Location eastus
```

Expected result: `ProvisioningState : Succeeded`.

![Resource group creation](https://github.com/user-attachments/assets/332855f8-ccf0-46cb-b56d-4f2e4de1d41c)

---

## 2. Create Azure Storage and a Private Container

### Storage Account

```powershell
New-AzStorageAccount `
  -ResourceGroupName sharesafely-rg `
  -Name sharesafelystorageacc `
  -Location eastus `
  -SkuName Standard_LRS `
  -Kind StorageV2
```

This creates a general-purpose v2 storage account using locally redundant storage.

### Blob Container

Use an authenticated storage context and create a private container:

```powershell
$context = New-AzStorageContext `
  -StorageAccountName sharesafelystorageacc `
  -UseConnectedAccount

New-AzStorageContainer -Name 'uploads-blob' -Context $context
```

Expected result: `uploads-blob` with `PublicAccess : Off`.

![Private blob container created](https://github.com/user-attachments/assets/27b3e16b-8d56-46de-bc2e-73fa51871546)

**Why it matters:** Objects in a private container are not anonymously readable. A scoped SAS token can grant temporary access to a particular blob.


---

## 3. Create Azure Key Vault

```powershell
New-AzKeyVault `
  -Location eastus `
  -Name sharesafely-keyvault `
  -ResourceGroupName sharesafely-rg
```

![Key Vault creation](https://github.com/user-attachments/assets/f852225b-5e98-490c-b166-109cb8779cb7)

### Store the Storage Connection String

The original lab retrieved a connection string and stored it as a secret named `ss-storageconnection`.

```powershell
$connectionString = (Get-AzStorageAccount `
  -ResourceGroupName sharesafely-rg `
  -Name sharesafelystorageacc).Context.ConnectionString

$secureSecret = ConvertTo-SecureString `
  -String $connectionString `
  -AsPlainText -Force

Set-AzKeyVaultSecret `
  -VaultName sharesafely-keyvault `
  -Name ss-storageconnection `
  -SecretValue $secureSecret
```

**Why Key Vault?** It provides centralized secret storage and access controls rather than embedding credentials in source code.

![Azure resources overview](https://github.com/user-attachments/assets/3a37aa9f-fb10-4b48-b441-c9b77254b307)

![Stored Key Vault secret](https://github.com/user-attachments/assets/d325584a-1af0-4746-98ce-cb2718f5af4d)



---

## 4. Provision the Ubuntu Application Server

Create an Ubuntu VM through **Azure Portal → Virtual machines → Create**.

- Choose the lab resource group and region.
- Configure SSH public-key authentication. Use a new or securely managed key pair.
- Select the appropriate VNet, subnet, and network security group.
- Connect over SSH using the matching private key.

![Create Ubuntu VM](https://github.com/user-attachments/assets/287e6dcc-5506-4a14-99a8-aee49e94a00e)

![SSH key configuration](https://github.com/user-attachments/assets/2bf16376-c230-4c10-aa9c-861b28f5017a)

![VM networking](https://github.com/user-attachments/assets/a61c26dc-4188-4061-9055-2331b5b62ae2)

![SSH connection](https://github.com/user-attachments/assets/e3c16e96-d76c-4f62-8937-68ca209685f4)

Update the OS:

```bash
sudo apt update && sudo apt upgrade -y
```

### Lab Network Access

The initial application listens on **TCP 3000**. The lab added an inbound NSG rule for that port.

![NSG inbound rule for port 3000](https://github.com/user-attachments/assets/36692702-ecd9-4b06-ad38-e420ae6f647c)



---

## 5. Install Node.js and Project Dependencies

Create a project directory and assign it to your login user:

```bash
sudo mkdir -p /home/cyril/projects/ShareSafely
sudo chown -R "$USER":"$USER" /home/cyril/projects/ShareSafely
cd /home/cyril/projects/ShareSafely
```

The original lab used NodeSource's Node.js 20 setup script:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v
```



![Node and npm versions](https://github.com/user-attachments/assets/0837d270-a5d8-4c87-b68f-9a69c34ffbf5)

Initialize the project and install dependencies **without `sudo npm`**:

```bash
npm init -y
npm install express multer dotenv @azure/storage-blob @azure/keyvault-secrets @azure/identity
```

| Package | Purpose |
|---|---|
| `express` | HTTP server and routes |
| `multer` | Multipart file uploads |
| `dotenv` | Local environment configuration |
| `@azure/storage-blob` | Azure Blob Storage client and SAS generation |
| `@azure/keyvault-secrets` | Key Vault API client (not yet used by the original app) |
| `@azure/identity` | Azure identity authentication (not yet used by the original app) |

### Azure CLI (Optional)

The lab installed Azure CLI for authentication and storage administration. Follow the supported installation instructions for your Ubuntu release; the original command was:

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az version
```

---

## 6. Create the Application Files

```bash
mkdir -p uploads views
```

```text
ShareSafely/
├── server.js
├── .env                  # local only; never commit
├── .gitignore
├── package.json
├── uploads/              # temporary files
└── views/
    └── index.html
```

### Basic HTML Form

Create `views/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ShareSafely</title>
</head>
<body>
  <h1>Upload File</h1>
  <form action="/upload" method="post" enctype="multipart/form-data">
    <input type="file" name="file" required>
    <button type="submit">Upload</button>
  </form>
</body>
</html>
```

### Node.js Backend

The following is a **cleaned-up lab implementation** of the original upload and one-hour SAS flow. It avoids exposing account credentials in this guide, generates unique blob names, limits upload size, and removes temporary files in a `finally` block. It still uses a shared storage key for demonstration and does **not** provide end-user authentication.

Create `server.js`:

```javascript
require('dotenv').config();

const express = require('express');
const multer = require('multer');
const fs = require('fs/promises');
const crypto = require('crypto');
const {
  BlobServiceClient,
  StorageSharedKeyCredential,
  generateBlobSASQueryParameters,
  BlobSASPermissions
} = require('@azure/storage-blob');

const app = express();
const upload = multer({
  dest: 'uploads/',
  limits: { fileSize: 10 * 1024 * 1024 }
});

const connectionString = process.env.AZURE_STORAGE_CONNECTION_STRING;
const accountKey = process.env.AZURE_STORAGE_KEY;
const containerName = 'uploads-blob';

if (!connectionString || !accountKey) {
  throw new Error('Missing Azure Storage environment variables');
}

const service = BlobServiceClient.fromConnectionString(connectionString);
const credential = new StorageSharedKeyCredential(service.accountName, accountKey);

app.use(express.static('views'));

app.post('/upload', upload.single('file'), async (req, res) => {
  if (!req.file) return res.status(400).send('Select a file first.');

  try {
    const blobName = crypto.randomUUID();
    const blob = service.getContainerClient(containerName).getBlockBlobClient(blobName);

    await blob.uploadFile(req.file.path, {
      blobHTTPHeaders: { blobContentType: req.file.mimetype }
    });

    const expiresOn = new Date(Date.now() + 60 * 60 * 1000);
    const sas = generateBlobSASQueryParameters({
      containerName,
      blobName,
      permissions: BlobSASPermissions.parse('r'),
      expiresOn
    }, credential).toString();

    const url = `${blob.url}?${sas}`;
    res.type('text/plain').send(`Upload complete. Link valid for one hour:\n${url}`);
  } catch (err) {
    console.error('Upload failed:', err);
    res.status(500).send('Upload failed.');
  } finally {
    await fs.unlink(req.file.path).catch(() => {});
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
```



### Local Environment Variables

Create `.env` using **placeholders only**:

```dotenv
AZURE_STORAGE_CONNECTION_STRING="<your-rotated-storage-connection-string>"
AZURE_STORAGE_KEY="<your-rotated-storage-account-key>"
```

Protect it and exclude it from Git:

```bash
chmod 600 .env
printf '.env\nnode_modules/\nuploads/\n' > .gitignore
```



---

## 7. Retrieve the Storage Key for the Original Lab Flow

The original lab authenticated using Azure CLI:

```bash
az login
```

![Azure CLI sign-in](https://github.com/user-attachments/assets/06bfe3b8-360b-4379-a1f3-880ebdba3563)

![Azure CLI authenticated](https://github.com/user-attachments/assets/d31652cc-e168-4a3e-910c-e13cd6ca192c)

It then listed account keys:

```bash
az storage account keys list \
  --account-name sharesafelystorageacc \
  --resource-group sharesafely-rg
```

![Storage account key listing (redact before publishing)](https://github.com/user-attachments/assets/f58ba7b7-e5c2-4b12-996c-5f29e4b59278)

**Why this was needed:** The original backend signed a service SAS using `StorageSharedKeyCredential`. This requires the storage account key. Prefer Microsoft Entra-based user delegation SAS in a hardened implementation.

---

## 8. Run and Test the Web App

Start the application:

```bash
node server.js
```

Expected output:

```text
Server running on port 3000
```

![Node server running](https://github.com/user-attachments/assets/85e6a134-8e0f-4af7-9e1c-0bde02facba2)

The original lab tested the VM's public IP at:

`http://52.146.18.200:3000/`

![Initial upload form](https://github.com/user-attachments/assets/971b4799-a2a3-44d0-a5d0-4991e116ab44)

### Upload a Test File

1. Select a test file using the form.
2. Click **Upload**.
3. The backend uploads the file to `uploads-blob`.
4. The app returns a **read-only SAS URL expiring in one hour**.
5. Open the URL to download the file.

![Select a file](https://github.com/user-attachments/assets/93ed3d7a-eeb2-420c-b48c-ca95f47890f8)

![Upload succeeded and SAS link returned](https://github.com/user-attachments/assets/15d153aa-5193-41aa-90c0-e9cad7f5e9f8)

![Download through SAS URL](https://github.com/user-attachments/assets/53d1c5a9-0e6c-45bd-96f9-b986706c5470)

### Fixing Upload Folder Permissions

The original lab encountered a local file permission issue. **Do not use `chmod 777 uploads`** as a lasting fix; it grants everyone write access.

Instead, give the application account ownership and limit access:

```bash
sudo chown -R "$USER":"$USER" uploads
chmod 700 uploads
```

Run the app as that unprivileged user.

### Verify the Blob

Open **Storage account → Containers → uploads-blob** and confirm the uploaded object exists.

![Uploaded file in Blob Storage](https://github.com/user-attachments/assets/e9318f1c-e545-466b-8da0-1523593e3165)

**Result:** The lab demonstrated upload, blob persistence, and temporary download access using SAS.

---

## 9. Optional: Improve the Frontend

The original lab replaced the basic HTML form with a more polished interface featuring:

- Blue gradient background
- Centered white upload card
- Upload icon
- Dashed file-selection area
- Styled upload button and hover state

![Updated ShareSafely interface](https://github.com/user-attachments/assets/f38286d5-5e4e-4795-86af-9aa0c66aef3e)

The upload form must continue to use:

```html
<form action="/upload" method="post" enctype="multipart/form-data">
  <input type="file" name="file" required>
  <button type="submit">Upload File</button>
</form>
```

The visual changes affect the user experience, not the backend storage or SAS flow.

---

## 10. Optional: Connect a Custom Domain with Cloudflare

**Goal:** Reach the app at `sharesafely.cyriltest.site` instead of the VM's public IP and port.

### Original Lab Method: HTTP on Port 80

The lab changed the Node.js listener from `3000` to `80`:

```javascript
app.listen(80, () => console.log('Server running on port 80'));
```

![Change application listening port](https://github.com/user-attachments/assets/d94cf783-a667-4bc5-9179-705922b73277)

In **Cloudflare → DNS → Records**, create an A record:

| Field | Value |
|---|---|
| Type | `A` |
| Name | `sharesafely` |
| IPv4 address | `52.146.18.200` (lab IP; confirm current VM address) |
| Proxy status | DNS only for direct-origin testing |

![Cloudflare DNS A record](https://github.com/user-attachments/assets/6d3e0435-f79b-40cc-873e-f2a84252d391)

Allow inbound **TCP 80** in the VM's NSG for the lab test.

![NSG rule for HTTP](https://github.com/user-attachments/assets/dbd97dd7-707f-44a8-aa3b-17b61b2d47d2)

The original lab ran `sudo node server.js` to bind port 80 and tested:

`http://sharesafely.cyriltest.site/`

![Custom domain resolves](https://github.com/user-attachments/assets/1e035ce3-a390-444d-b363-e1177e855a9a)

![Upload still works through domain](https://github.com/user-attachments/assets/02b372f5-6d04-42cc-abfd-c6cfa85570dc)





### Recommended Deployment Improvement

Keep Node.js on an unprivileged loopback port (for example, `127.0.0.1:3000`) and place **Nginx** or another reverse proxy in front of it with HTTPS on port 443. Use a trusted TLS certificate and redirect HTTP to HTTPS. Restrict direct access to port 3000. For a larger deployment, consider Azure App Service or Azure Application Gateway and managed identity.

---

## 11. Troubleshooting

| Symptom | Check |
|---|---|
| App fails at startup | `.env` values, Node version, dependencies, container name |
| `EACCES` during upload | Ownership and permissions on `uploads/` |
| Browser cannot reach VM | Public IP, NSG inbound rule, OS firewall, listening port |
| Blob upload fails | Connection string/key validity, container existence, storage firewall |
| SAS link returns 403 | Token expiration, signing key, SAS permissions, storage network restrictions |
| DNS hostname does not resolve | Cloudflare A record, correct public IP, DNS propagation |
| Domain works but uploads fail | Browser network requests, reverse proxy limits, server logs |

---

## 12. Project Summary

| Component | Role |
|---|---|
| `sharesafely-rg` | Azure resource group |
| `sharesafelystorageacc` | Blob Storage account |
| `uploads-blob` | Private file container |
| `sharesafely-keyvault` | Storage secret repository in lab |
| Ubuntu VM | Application host |
| Node.js / Express / Multer | HTTP server and upload handling |
| SAS URL | Read-only, one-hour blob access |
| Cloudflare | Custom DNS record for `sharesafely.cyriltest.site` |

### Outcome

**Demonstrated:** A browser-based upload workflow that stores files in Azure Blob Storage and returns time-limited download URLs. The application was also accessed through a Cloudflare-managed hostname.

**Not yet implemented:** End-user authentication, actual Key Vault retrieval by the app, HTTPS for the original HTTP deployment, or production-grade upload security.

### Skills Demonstrated

Azure PowerShell · Blob Storage · Key Vault concepts · Linux administration · Node.js/Express · SAS permissions · Azure networking · DNS configuration · Troubleshooting

### Next Steps

1. Rotate any exposed storage account keys and update dependent secrets.
2. Replace shared keys with managed identity and user delegation SAS.
3. Add user authentication and authorization before issuing links.
4. Deploy HTTPS, restrict ingress, and add file scanning and retention controls.
5. Remove unused VM and storage resources to control Azure costs.
