# Laboratorio semana 04 - AWS + Lambda Integration

## Pre-requisitos
- AWS CLI instalado
- Terraform instalado
- Node.js y npm instalados (para generar los zips de las lambdas)

## Configurando las credenciales
aws configure --profile "perfil"
```bash
- AWS Access Key ID: 
- AWS Secret Access Key:
- Default region name: us-east-1
- Default output format: json
```

## Verificacion que las credenciales estan funcionando:
```bash
aws sts get-caller-identity --profile perfil
```

## Inicializar terraform
```bash 
cd terraform 
```
```bash 
terraform init 
```

##  Creacion de los workspaces
```bash
terraform workspace new dev
terraform workspace new qa
terraform workspace new prod
```

##  Seleccionar el entorno deseado
```bash
terraform workspace select dev
```

##  Listar los workspaces y verificar en que workspaces esta
```bash
terraform workspace list
```

## Revisar el plan
```bash
terraform plan
```

## Provisionar la infraestructura
```bash
terraform apply
```
Al finalizar se mostrarán los outputs con la URL de la API (`api_url`).

### Probamos la Api
Reemplaza `API_URL` con el valor del output `api_url`:
```bash
curl.exe -X POST "https://vemxr136i4.execute-api.us-east-1.amazonaws.com/upload" -H "Content-Type: multipart/form-data" -F "image=@C:\Users\Marlon\Downloads\gatosuicida.jpg"
```
Te mostrará un mensaje de confirmación, entonces se subió la imagen y ya está procesada para la reducción de tamaño.

## Destruccion de la infraestructura
```bash
terraform destroy
```