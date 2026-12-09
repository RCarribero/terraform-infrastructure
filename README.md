# Terraform Infrastructure — AWS learning lab

Repositorio de práctica para modelar infraestructura de AWS con Terraform. El código describe componentes como VPC, balanceador de carga, EC2/Auto Scaling, Lambda, IAM y Systems Manager.

## Estado verificado

Esta revisión fue estática: no se ejecutaron `terraform init`, `fmt`, `validate`, `plan` ni `apply`. No hay evidencia verificada aquí de una infraestructura desplegada ni de alta disponibilidad operativa. Trata el repositorio como laboratorio formativo y no ejecutes `apply` en una cuenta con recursos o costes asociados.

La revisión identificó tareas pendientes antes de recomendarlo para producción:

- Retirar del control de versiones el estado de Terraform y los `terraform.tfvars`; mantener ejemplos sanitizados.
- Parametrizar el backend y eliminar el perfil AWS local fijado en el código.
- Restringir la política IAM que permite `lambda:InvokeFunction` sobre `*`.
- Sustituir el certificado autofirmado antes de cualquier uso público.
- Añadir `fmt`, `validate`, TFLint y análisis IaC a CI.

## Objetivo del laboratorio

Practicar módulos Terraform y revisar planes de cambios sin crear infraestructura facturable. Antes de usar AWS, completa la limpieza de estado/variables, revisa permisos y calcula los costes de los recursos.

